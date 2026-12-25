# 接入已有事件循环

## Unreal Editor

在编辑器 Python 主线程运行。沿用技能主文的页面和 `@app.on("text.count")` 回调时，将脚本开头至创建窗口的部分换成下面的代码。注册完业务回调后只执行 `app.start()`，保留模块级 `app` 引用并把控制权交还编辑器。去掉独立脚本的 `while` 循环、休眠和紧跟启动的退出清理。

```python
from pathlib import Path

import my_wry
from my_wry_host import make_ue_app

web = Path(__file__).resolve().parent / "web"
native = my_wry.MyWryAPP(my_wry.Mode.normal, web, title="字数统计")
app = make_ue_app(native)
```

从 UE Python 控制台执行脚本时，将 `script_path` 设为目标脚本的绝对路径字符串。先 `import runpy`，再用 `panel = runpy.run_path(script_path, run_name="__main__")["app"]`。这样脚本能用 `__file__` 定位网页，控制台也保留了窗口引用。

- **绑定与派发**　组合后在 `app` 上注册回调。原生窗口只有一个就绪回调槽位，直接调用 `app.native.ready()` 会覆盖 Slate 绑定。用 `@app.ready` 时宿主先绑定，再调用业务函数。
- **每帧预算**　适配器自动注册 Slate Post Tick，每窗口每帧最多处理一个事件。UE 对象操作留在主线程，较长操作可拆成多帧。需要调整预算时，从 `dataclasses` 导入 `replace`，从 `my_wry_host` 导入 `App, make_ue_host`，改用 `App(native, replace(make_ue_host(), poll=lambda w: w.poll(max_events=3, max_time_ms=5)))`。不要重复注册派发 Tick。
- **资源释放**　在启动前用 `@app.on_close` 注册一个无参数函数，集中释放业务资源。它只在宿主包装类 `App` 上提供，重复注册会替换。每次启动最多执行一次，覆盖主动停止、检测到原生关闭、启动失败和编辑器退出。隐藏窗口不会触发清理。适配器统一管理 UE 退出回调。
- **关闭与重开**　在包装对象上调用 `app.stop()`。后续帧确认 `app.is_running()` 为假后才可调用 `app.wait()` 检查原生错误，运行期间调用会抛出 `RuntimeError`。重复执行入口时，若已有窗口仍在运行且希望复用，调用 `app.show()`。丢弃旧实例前清除业务回调。`app.clear_handlers()` 保留宿主绑定和 `on_close`。

## 其他宿主

用 `my_wry_host.App(native, host)` 包装原生窗口。通过 `Host(register_tick=..., wait=wait_after_close)` 接入主循环，`Host` 和 `wait_after_close` 均从 `my_wry_host` 导入。提供的 `register_tick(tick)` 应在宿主主线程周期调用无参数的 `tick()`，并返回只注销这次注册的无参数函数。多个窗口可共用同一个 `Host`。默认 `Host()` 不会自动驱动事件循环。

验证时确认窗口打开后宿主仍可交互，页面请求能在主线程执行。关闭窗口后检查该窗口的 Tick 已注销，重新打开后一次请求只触发一次业务回调。
