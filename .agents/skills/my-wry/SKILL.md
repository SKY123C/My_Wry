---
name: my-wry
description: 用 my_wry（MyWryAPP、my_wry_host、python_bridge.js）创建、修改或调试 Windows WebView2 桌面窗口和 Unreal Editor 面板。适用于把本地网页接入 Python、处理回调超时、推送进度、传输实时二进制帧或截取窗口内容。
---

# 用 my_wry 开发窗口工具

目标运行环境为 Windows x64、64 位 CPython 3.9 或更高版本及 WebView2。先看目标程序由谁驱动事件循环。独立脚本按下文在 Python 主线程派发事件。Unreal Editor 或其他已有主循环的宿主先读 [宿主接入](references/hosts.md)，让宿主调度回调。

每个窗口使用一个 `my_wry.MyWryAPP`，在同一实例上注册回调、启动窗口和派发事件。若已有代码用 `my_wry.start()` 打开默认窗口，配套用模块级 `my_wry.on()` 和 `my_wry.poll()`，它们只操作默认窗口。

## 准备本地页面

- 自定义页面用 `my_wry.Mode.normal`。将 `resource_root` 指向包含 `index.html` 的静态目录，按脚本位置解析路径。只放可信的网页资源。使用 Vite 时可设 `base: "./"`，指向构建产物目录。
- 让页面导入与原生扩展配套的 `python_bridge.js`。使用发行包时，在目标解释器中执行 `from importlib.metadata import distribution`，再用 `distribution("my-wry").locate_file("python_bridge.js")` 定位。直接使用原生扩展时，取同一构建提供的桥文件。静态页面将它复制到入口旁，打包项目可直接导入模块。整个页面共用一份桥模块，重复加载不同副本会覆盖全局回调。
- 仅测试内置页或回调热重载时用 `my_wry.Mode.Test`。此模式会重载 action 回调所在模块，须把回调定义在可导入的独立模块顶层，避开 `__main__`。

## 跑通一次网页到 Python 的调用

下面的独立脚本 `run.py` 与 `web/` 同级。`start()` 异步创建窗口，先注册同步回调。回调从 `event.data` 读取并校验参数，返回可由 `json.dumps()` 序列化的值。不要直接返回协程、路径对象、二进制数据或 UE 对象。

```python
import time
from pathlib import Path

import my_wry

app = my_wry.MyWryAPP(
    my_wry.Mode.normal,
    resource_root=Path(__file__).resolve().parent / "web",
    title="字数统计",
    inner_size=(480, 240),
)


@app.on("text.count")
def count_text(event: my_wry.Event) -> dict[str, int]:
    text = event.data.get("text")
    if not isinstance(text, str):
        raise ValueError("text 必须是字符串")
    return {"count": len(text)}


app.start()
try:
    while app.is_running():
        app.poll(max_events=10, max_time_ms=5)
        time.sleep(0.01)
finally:
    app.stop()
    try:
        app.wait()
    finally:
        app.clear_handlers()
```

在 `web/index.html` 中按同名 action 传入 JSON 对象。用 `python run.py` 启动，点击“统计”应显示“3 个字符”。

```html
<!doctype html>
<meta charset="utf-8">
<input id="text" value="你好呀" aria-label="待统计文本">
<button id="count">统计</button>
<output id="result"></output>
<script type="module">
  import { invokePython } from "./python_bridge.js";
  const result = document.querySelector("#result");
  document.querySelector("#count").onclick = async () => {
    try {
      const text = document.querySelector("#text").value;
      const reply = await invokePython("text.count", { text });
      result.textContent = reply.count + " 个字符";
    } catch (error) {
      result.textContent = error.message;
    }
  };
</script>
```

`invokePython(action, data, options)` 返回 Promise。第三个参数可传 `{ elementId, value, timeoutMs }`，前两项用字符串，供 Python 读取 `event.element_id`、`event.value`。桥管理 `event.request_id`。回调抛错、返回值序列化失败或超时都会拒绝 Promise。默认超时 10 秒，超时不会取消已提交的 Python 操作，重试有副作用的动作前先核对执行结果。

## 选择消息方向

| 需求 | 调用方式 |
| --- | --- |
| 网页请求数据或启动任务 | `await invokePython("task.start", { task_id })` 对应 `@app.on("task.start")`。耗时任务先返回任务 ID，把可脱离主线程的工作放到后台。 |
| Python 主动更新网页 | 网页先从桥导入 `onPythonEvent`，用 `const off = onPythonEvent("task.progress", update)` 订阅，再启动任务。Python 用 `app.publish("task.progress", {"percent": 50})` 推送。完成或卸载时调用 `off()`。 |
| 工作线程通知 Python 主线程 | `app.emit("refresh")` 只将动作名入队，由下次 `poll()` 调用 `@app.on("refresh")`。若要携带结果，可放入线程安全队列供回调读取。 |
| 只需最新画面或采样数组 | 读 [二进制流](references/streams.md)，使用 `create_stream()` 和 `openStream()`。控制消息继续走 JSON。 |

`publish()` 可从工作线程调用，不等待回复，也不重放。并发任务在推送中带上任务 ID，页面按 ID 过滤。关闭窗口时通知工作线程停止，处理窗口已关闭时的 `RuntimeError`。

## 窗口控制与排查

- **无响应或超时**　普通浏览器没有 WRY IPC。在真实窗口中核对桥路径、`app.registered_actions()` 和主线程派发。每个窗口单独 `poll()`，`is_running()` 和 `wait()` 不派发事件。嵌套调用 `poll()` 会直接返回，工作线程调用会报错。
- **卡顿或队列已满**　每次 `poll()` 只处理调用前已有的事件。`max_events` 和 `max_time_ms` 可省略，传入时须大于零。时间限制只在回调之间检查。网页请求与 `emit()` 共用 256 个普通事件位置，队列满时应降低消息频率。
- **窗口控制**　在启动前用 `@app.ready` 注册接收整数 HWND 的回调。`get_window_handle()` 可能返回 `None`。用 `set_title(title)`、`set_size(width, height)`、`set_position(x, y)` 调整窗口，尺寸和坐标用逻辑像素，宽高为正整数。
- **截图为空或过早**　`ready` 只表示原生窗口就绪。等网页完成业务渲染后再通知 Python 截图。`app.screenshot()` 同步返回可见网页区域的 PNG 字节，传入 PNG 或 JPEG 路径则写入文件并返回 `None`。确保父目录存在，注意同名文件会被覆盖。为避免阻塞宿主，可在工作线程截图。
- **关闭后仍在运行**　`@app.exit` 接收一个 `my_wry.Event` 并接管关闭按钮。调用 `app.hide()` 后可用 `app.show()` 恢复，真正退出需调用 `app.stop()`。沿用默认关闭行为时无需注册此回调。

## 验证改动

在目标宿主中验证一次成功请求、一次错误响应和窗口关闭。以上面的字数统计为例，正常输入应显示字符数，传入 `{ text: 42 }` 应让网页收到包含“text 必须是字符串”的错误。关闭后确认窗口停止、后台任务退出。若只能在普通浏览器预览页面，说明哪些桥接行为尚未验证。
