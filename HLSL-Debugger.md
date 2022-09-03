使用HLSL调试工具：https://docs.microsoft.com/en-us/visualstudio/debugger/graphics/hlsl-shader-debugger?view=vs-2022
原理：
GPU是多线程的架构，因此 GPU Debugger 无法像cpu一样在运行的过程中暂停设置断点。GPU Debugger通过打印日志的方式还原运行场景，再利用CPU工具模拟断点调试