# 传输最新一帧二进制数据

适合实时预览、点云和采样。生产者可以覆盖尚未读取的旧包，序号跳跃是正常现象。若每包都必须保存，在生产端另行记录。只向可信的本地页面开放流，确认当前扩展有 `create_stream`、桥模块导出 `openStream`，且 WebView2 支持 SharedBuffer。

## Python 写入

在 `app.start()` 前执行 `stream = app.create_stream("samples", capacity=1024)` 并保留强引用，避免网页先于流打开。运行期间也可以创建，需协调好打开顺序。名称去除首尾空格后须非空且在窗口内唯一。`capacity` 是单包字节上限，例如 BGRA8 画面需预留宽 × 高 × 4 字节。

用 `stream.write(bytes([0, 255, 16]))` 提交一个完整包。可在工作线程写入，返回从 1 开始的递增序号。允许空包，超出容量会抛出 `ValueError`。优先传 `bytes` 或 `bytearray`，其他缓冲区会先按 C 顺序复制。两端需约定格式、维度和字节序。释放流对象、调用 `stream.close()` 或窗口结束都会关闭流，窗口重启时重新创建。

## 网页读取

一个流只支持一个读取者。将下面的代码放入页面的 ES 模块。每轮读完并释放后才调度下一轮。没有新包时 `acquireLatest()` 返回 `null`。流的读写由原生层处理，普通网页请求仍依赖 Python 主线程派发。

```javascript
import { openStream } from "./python_bridge.js";

async function preview() {
  const reader = await openStream("samples");
  window.addEventListener("pagehide", () => reader.close(), { once: true });
  try {
    while (!reader.closed) {
      await new Promise(resolve => requestAnimationFrame(resolve));
      if (reader.closed) break;
      const frame = await reader.acquireLatest();
      if (!frame) continue;
      try {
        console.log(frame.sequence, frame.data.byteLength, frame.data[0]);
      } finally {
        frame.release();
      }
    }
  } finally {
    reader.close();
  }
}

preview().catch(error => console.error("读取失败", error));
```

**只读共享内存**　`frame.data` 是只读 `Uint8Array`，写入可能导致渲染进程崩溃。其他类型的视图必须限定在本包的 `byteOffset` 和 `byteLength` 内，底层缓冲区包含三个槽位。要修改数据或在释放后使用，先用 `frame.data.slice()` 复制。释放后不能再访问原视图。

`reader.close()` 仅断开读取者，Python 仍可继续写入。刷新页面后重新打开流可获取最新包。打开与读取失败会拒绝 Promise，默认超时 10 秒。

## 由同进程原生库写入

仅在已有原生写入接口时使用 `stream.write_into(writer)`。它在调用线程同步调用 `writer(mapping_handle, offset, capacity)`。Win32 文件映射句柄只在回调期间借用，禁止保存、关闭或跨进程传递。只向指定槽位写入，返回前完成写入并解除自己的映射，期间不能重入同一流。

`writer` 返回实际写入字节数，范围为 1 到 `capacity`。失败保留上一完整包。成功时 `write_into` 返回序号，未连接时返回 `None` 且不调用回调，写入期间断开也不会发布该帧。

验证时向新流写入上面的示例包，网页应打印 `1 3 0`，分别对应序号、字节数和首字节。释放后若没有新写入，再次读取应得到 `null`。刷新页面重新打开流，确认仍能读到最新包。
