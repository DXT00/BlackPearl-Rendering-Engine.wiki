使用HLSL调试工具：Pix on Windows<br />
文档: [Pix on Windows Document](https://devblogs.microsoft.com/pix/documentation/)<br />
原理：<br />
GPU是多线程的架构，因此 GPU Debugger 无法像cpu一样在运行的过程中暂停设置断点。GPU Debugger通过打印日志的方式还原运行场景，再利用CPU工具模拟断点调试<br />