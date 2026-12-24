# My Wry

用 Python 在 Windows 上打开 WebView2 桌面窗口，让网页调用 Python 函数、接收任务进度并保存截图。既可以在独立脚本中使用，也可以接入 Unreal Editor 的主线程事件循环。

**[下载最新版 wheel](https://github.com/SKY123C/My_Wry/releases/latest)** · [所有版本](https://github.com/SKY123C/My_Wry/releases)

## 安装

需要 Windows x64、64 位 CPython 3.9 或更高版本，以及 Microsoft Edge WebView2 运行时。安装包名为 `my-wry`，Python 导入名为 `my_wry`。

在 Releases 的 **Assets** 中下载以 `.whl` 结尾的文件。GitHub 自动生成的 Source code 压缩包只包含使用说明。在下载目录打开 PowerShell，按实际版本替换文件名。

```powershell
python -m pip install .\my_wry-0.1.0-cp39-abi3-win_amd64.whl
python -c "import my_wry, my_wry_host; print(my_wry.__version__)"
```

文件名里的 `cp39-abi3` 表示最低支持 CPython 3.9。使用 Python 3.11 等更高版本也可以安装同一个 wheel。嵌入式宿主需要能从自己的 Python 搜索路径导入这两个模块。

## 打开第一个窗口

在独立 Python 脚本中运行以下代码。窗口会显示内置测试页，关闭窗口后脚本退出。

```python
import time

import my_wry

app = my_wry.MyWryAPP(my_wry.Mode.Test)
app.start()
try:
    while app.is_running():
        app.poll(max_events=10, max_time_ms=5)
        time.sleep(0.01)
finally:
    app.stop()
    app.wait()
    app.clear_handlers()
```

`start()` 异步创建窗口。每个窗口使用一个 `MyWryAPP` 实例，各自维护页面、事件队列和回调。`stop()` 请求关闭，`wait()` 等待关闭完成。

**请在 Python 主线程定期调用 `poll()`。** 网页请求、`emit()`、窗口就绪和关闭按钮事件都会先入队。`is_running()` 和 `wait()` 不派发事件。在 Unreal Editor 中使用下文的 `make_ue_app()`，让编辑器按帧派发事件。

## 加载自己的页面

普通模式从 `resource_root` 指定的目录加载 `index.html`。相对路径的 JS、CSS、图片、字体和 WASM 资源都从该目录读取。缺少入口文件时，`start()` 会抛出异常。

### 准备网页

在工作目录创建 `web` 文件夹，并从安装包中复制随附的 JavaScript 模块。

```powershell
New-Item -ItemType Directory -Force -Path .\web | Out-Null
$bridge = python -c "from importlib.metadata import distribution; print(distribution('my-wry').locate_file('python_bridge.js'))"
Copy-Item -LiteralPath $bridge -Destination .\web\python_bridge.js
```

将以下内容保存为 `web/index.html`。点击按钮后，网页会把名字发给 Python 并显示返回值。

```html
<!doctype html>
<meta charset="utf-8">
<title>My Wry</title>
<button id="hello">向 Python 打招呼</button>
<output id="result"></output>
<script type="module">
  import { invokePython } from "./python_bridge.js";

  document.querySelector("#hello").onclick = async () => {
    const output = document.querySelector("#result");
    try {
      const reply = await invokePython("greet", { name: "小明" });
      output.textContent = reply.message;
    } catch (error) {
      output.textContent = error.message;
    }
  };
</script>
```

### 注册 Python 回调

在 `web` 的上一级目录运行以下脚本。点击按钮后，页面会显示 Python 返回的问候语。

```python
import time
from pathlib import Path

import my_wry

app = my_wry.MyWryAPP(
    my_wry.Mode.normal,
    resource_root=Path("web"),
    title="My Wry",
    inner_size=(800, 560),
)


@app.on("greet")
def greet(event: my_wry.Event) -> dict[str, str]:
    return {"message": f"你好，{event.data['name']}！"}


app.start()
try:
    while app.is_running():
        app.poll()
        time.sleep(0.01)
finally:
    app.stop()
    app.wait()
    app.clear_handlers()
```

`invokePython()` 返回 Promise，默认超时为 10 秒。Python 回调的返回值应能由 `json.dumps()` 序列化。Python 异常或序列化失败时，Promise 会被拒绝。

| `Event` 属性 | 内容 |
| --- | --- |
| `action` | 注册的动作名称，例如 `greet` |
| `data` | 网页传入的字典 |
| `request_id` | 请求标识，单向事件可以为空 |
| `element_id`、`value` | 通过 `invokePython` 的第三个参数传入的 `elementId` 和 `value` |

内置的 `Mode.Test` 用于测试按钮热重载。点击“开始旅程”会触发 `test` 事件。使用 `@app.on("test")` 时，将回调写在可导入的独立模块中，测试模式会在每次点击前重新加载该模块。普通模式可以像上例一样直接在主脚本中注册回调。

## 从 Python 推送进度

在任务开始前，先在网页中订阅事件。页面不再需要监听时调用返回的函数取消订阅。

```javascript
import { onPythonEvent } from "./python_bridge.js";

const unsubscribe = onPythonEvent("task.progress", ({ percent }) => {
  document.querySelector("#result").textContent = percent + "%";
  if (percent === 100) unsubscribe();
});
```

在 Python 任务中调用 `app.publish("task.progress", {"percent": 50})` 即可更新页面。耗时任务可以在工作线程执行，主线程继续派发回调。`publish()` 不等待网页回复，页面刷新或窗口关闭后不会重放旧消息。高频更新建议仅在百分比变化时发送。

## 网页截图

`app.screenshot()` 截取 WebView2 当前显示的网页区域，范围随滚动位置变化。图片不含系统标题栏、窗口边框和视口外的内容。

```python
from pathlib import Path

import my_wry

app = my_wry.MyWryAPP(my_wry.Mode.Test)
app.start()
try:
    png = app.screenshot()                 # 返回 PNG 格式的 bytes
    app.screenshot(Path("窗口.png"))       # 保存到文件，返回 None
    app.screenshot("preview.jpg")          # 保存为 JPEG
finally:
    app.stop()
    app.wait()
```

每次调用都会截取新的一帧。如需保留同一帧的文件和二进制数据，可用 `Path("窗口.png").write_bytes(png)`。文件路径支持字符串和 `PathLike`，扩展名为 `.png` 或省略时保存 PNG，`.jpg` 和 `.jpeg` 保存 JPEG。父目录需已存在，同名文件会被覆盖。其他扩展名会引发 `ValueError`，文件写入失败会引发 `OSError`。

可以在 `start()` 后直接调用。截图会同步等待网页加载和 WebView2 截图完成，合计最多等待 15 秒，等待期间释放 GIL。窗口未启动、正在关闭、截图失败或等待超时会引发 `RuntimeError`。如果页面还要异步获取业务数据，请在数据渲染完成后再触发截图。为避免阻塞宿主界面，可在 Python 工作线程调用。

`my_wry_host.App` 也提供相同接口。用 `my_wry.start(...)` 打开的默认窗口可通过 `my_wry.screenshot()` 或 `my_wry.screenshot(path)` 截图。

## 窗口和事件

- `title` 和 `inner_size=(宽, 高)` 是可选的关键字参数，尺寸使用逻辑像素。默认内容区为 800 × 560，宽高都必须为正整数。
- 在 `start()` 前用 `@app.ready` 注册接收整数 `hwnd` 的函数。原生窗口就绪后，下一次 `poll()` 会调用它。此时网页可能仍在加载。
- `app.get_window_handle()` 在句柄尚未就绪或已请求关闭时返回 `None`。隐藏窗口保留句柄，重新启动后需要重新获取。
- `app.hide()` 隐藏窗口，`app.show()` 恢复窗口并获取焦点。两者都不会重新触发 `ready`。

若希望点击关闭按钮时隐藏窗口，可在 `start()` 前注册以下回调。注册后需要主动调用 `app.stop()` 才会真正退出。

```python
@app.exit
def on_exit(_event: my_wry.Event) -> None:
    app.hide()
```

### 回调派发

使用模块级 `my_wry.start()` 打开默认窗口时，调用 `my_wry.poll()` 派发回调。使用实例时，每个窗口都需要自己的 `app.poll()`。

- `app.poll()` 只处理本实例在调用开始时已有的事件。新事件留给下一次调用。在回调内嵌套调用同一扩展的任一窗口的 `poll()` 会直接返回。工作线程可以 `emit()`，调用 `poll()` 会抛出 `RuntimeError`。
- `max_events` 限制一次调用的事件数，`max_time_ms` 限制开始下一个事件前的累计耗时。两者可单独使用，省略时不限，指定时必须为正数。任意一项达到上限就返回。单个回调可能超时，运行中不会被中断。
- 网页请求和 `emit()` 共享每个窗口的 256 个普通事件位置，按入队顺序处理。队列满时，新的 `emit()` 抛出 `RuntimeError`，带请求 ID 的网页调用直接收到错误，已有事件不会被覆盖。
- 原生 `ready` 和关闭请求各有一个独立位置，按就绪、关闭、普通事件的顺序派发，均计入预算。连续点击关闭时会合并尚未处理的关闭请求。停止或关闭窗口会丢弃该窗口的积压事件，`clear_handlers()` 也会取消本批次中尚未执行的事件。
- 如果宿主在一段不可重入的业务操作中主动运行嵌套消息循环，宿主应在该操作结束后再调用 `poll()`。派发保护只能识别当前正在执行的 WRY 回调。

## 在 Unreal Editor 中使用

`my_wry_host.make_ue_app` 会绑定 Slate 父窗口，并自动注册主线程 Tick。请保留 `app` 引用，让编辑器继续运行自己的事件循环。

```python
import my_wry
from my_wry_host import make_ue_app

app = make_ue_app(my_wry.MyWryAPP(my_wry.Mode.Test))

@app.ready
def on_ready(hwnd: int) -> None:
    print("Slate 已绑定窗口", hwnd)

app.start()
```

每个原生窗口只能保存一个 `ready` 回调。先组合窗口再使用 `@app.ready`，宿主绑定会先于业务回调执行。再次注册只替换业务回调。`app.clear_handlers()` 清空业务回调和待处理事件，保留宿主绑定。直接调用 `app.native.ready()` 注册会覆盖组合逻辑。

UE 每次 Slate Post Tick 为每个窗口最多派发一个事件。要调整预算，可使用 `replace(make_ue_host(), poll=lambda window: window.poll(max_events=3, max_time_ms=5))`，其中 `replace` 来自 `dataclasses`。手动调用 `app.poll()` 时使用该次传入的参数。

### 退出与资源释放

`make_ue_app(native)` 和 `App(native, make_ue_host())` 共用一个 UE Python 退出回调。正常退出编辑器时，适配器会逐个注销 Slate Tick、释放工具资源、请求关闭窗口、等待原生窗口结束并清除回调。隐藏的窗口也会清理。某个工具清理失败时，错误会写入 UE 日志，其余窗口会继续清理。业务脚本无需再注册 `unreal.register_python_shutdown_callback`。

工具有额外资源时，在启动前调用 `app.on_close(library.close)` 或使用 `@app.on_close` 注册一个无参数清理函数。每次启动只清理一次，覆盖主动停止、检测到原生窗口关闭、启动失败和 UE 退出。重复注册会替换之前的清理函数。`app.clear_handlers()` 保留这个生命周期回调。

`@app.exit` 仍用于接管关闭按钮。若它只调用 `app.hide()`，窗口会继续运行，暂时不执行清理。UE 退出时会直接停止窗口，跳过关闭按钮逻辑。

调用 `app.stop()` 后，在后续帧中等 `app.is_running()` 返回假，再用 `app.wait()` 检查原生错误。窗口运行期间调用 UE 适配器的 `wait()` 会抛出 `RuntimeError`，以免阻塞编辑器。

## 自定义宿主

在其他嵌入式环境中，可用 `my_wry_host.App(native, host)` 为每个原生实例设置窗口行为。在主线程创建窗口，并在解释器退出前关闭窗口、等待停止和清理回调。回调只支持 CPython 主解释器。

| Host 参数 | 默认行为 | 自定义方式 |
| --- | --- | --- |
| `on_ready` | 无额外处理 | 接收整数 `hwnd`，在 Python 主线程绑定宿主窗口 |
| `show` | `window.show()` | 接收原生窗口，自行决定何时发出显示请求 |
| `wait` | `window.wait()` | 接收原生窗口，嵌入式宿主可复用 `wait_after_close` |
| `register_tick` | 不注册 | 接收零参数函数 `tick`，在宿主主线程周期调用它，返回本次注册的注销函数 |
| `track_app` | 不跟踪 | 启动时接收当前 `App`，供宿主管理退出清理 |
| `poll` | `window.poll()` | 每次宿主 Tick 调用，接收原生窗口。UE 默认使用 `window.poll(max_events=1)` |

例如，以下策略只定制显示和等待。`show` 和 `wait` 接收原生实例，可直接调用原生方法。若要保留 UE 的绑定和 Tick，可用 `dataclasses.replace(make_ue_host(), show=show_window)` 替换单项行为。

```python
import my_wry
from my_wry_host import App, Host, wait_after_close

def show_window(window: my_wry.MyWryAPP) -> None:
    print("请求显示窗口", window.get_window_handle())
    window.show()

host = Host(show=show_window, wait=wait_after_close)
app = App(my_wry.MyWryAPP(my_wry.Mode.Test), host)
```

同一个 `Host` 可以给多个窗口复用。每个 `App` 单独管理自己的 Tick 注册，在启动失败、请求停止或检测到窗口已关闭时注销。
