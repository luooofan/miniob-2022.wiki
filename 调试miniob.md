# miniob官方给出了关于调试的文档,可以先浏览一下
https://oceanbase.github.io/miniob/dev-env/how_to_dev_miniob_by_vscode.html
# 创建task.json文件
1.用vscode打开miniob工作目录
2.在工程目录的.vscode目录下新建tasks.json
  鼠标右键.vscode目录，选择新建文件,命名为tasks.json。
![image](https://github.com/luooofan/miniob-2022/assets/53695503/33345b93-944a-442e-aec7-b05c982f8f00)
![image](https://github.com/luooofan/miniob-2022/assets/53695503/1a7ba3e3-d093-460a-8948-3b35514156b1)

 将以下内容复制到新创建的tasks.json文件中(如果新创建的文件中有内容，就先全部删除掉)。
`{
    "options": {
        "cwd": "${workspaceFolder}/build"
    },
    "tasks": [
        {
            "label": "cmake",
            "command": "cmake",
            "args": [
                "-DDEBUG=ON",
                ".."
            ]
        },
        {
            "label": "make",
            "command": "make",
            "args": [
                "-j",
                "4"
            ]
        },
        {
            "label": "CMake Build",
            "dependsOn": [
                "cmake",
                "make"
            ]
        }
    ],
    "version": "2.0.0"
}`

3.在工程目录的.vscode目录下新建launch.json
 将以下内容复制到新创建的tasks.json文件中(如果新创建的文件中有内容，就先全部删除掉)。
`{
    // 使用 IntelliSense 了解相关属性。 
    // 悬停以查看现有属性的描述。
    // 欲了解更多信息，请访问: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "(gdb) 启动",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build_debug/bin/observer",
            "args": ["-f", "../../etc/observer.ini"],
            "stopAtEntry": false,
            "cwd": "${fileDirname}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "为 gdb 启用整齐打印",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                },
                {
                    "description":  "将反汇编风格设置为 Intel",
                    "text": "-gdb-set disassembly-flavor intel",
                    "ignoreFailures": true
                }
            ],
            "preLaunchTask": "CMake Build"
        },
        {
            "name": "(gdb) attach",
            "type": "cppdbg",
            "request": "attach",
            "program": "${workspaceFolder}/build_debug/bin/observer",
            "processId":"${command:pickProcess}",
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "为 gdb 启用整齐打印",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                },
                {
                    "description":  "将反汇编风格设置为 Intel",
                    "text": "-gdb-set disassembly-flavor intel",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}`

注意:
program：该选项指编译出来的可执行文件的路径,本文中路径为"${workspaceFolder}/**build_debug**/bin/observer",之所以于官方文档不同，是因为使用命令**bash build.sh**编译项目时，会生成debug版的miniob，源文件会存储在build_debug目录下。
request:该选项用于指定调试器连接到正在运行的目标程序的方式。

可以看到，在配置文件lauch.json中的configurations数组中，有两个元素，一个名为"name": "(gdb) 启动",另一个为"name": "(gdb) attach",在调试过程中，通常有两种方式可以连接调试器到目标程序：
* "request": "launch"：这种方式是启动目标程序，并在启动时自动连接调试器。调试器会在目标程序启动后立即连接，并开始调试。
* "request": "attach"：这种方式是在目标程序已经运行时手动连接调试器。调试器会等待目标程序启动，并在目标程序运行时手动连接到它。
使用 "request": "attach" 时，你需要在调试配置中提供一些额外的信息，例如目标程序的进程 ID 或调试器连接的地址和端口号。这些信息可以通过调试配置中的 "processId"、"host" 和 "port" 字段来指定。
总之，"request": "attach" 选项表示调试器将手动连接到正在运行的目标程序，而不是在启动时自动连接。这种方式适用于已经在运行的程序，或者需要手动触发调试器连接的情况。


