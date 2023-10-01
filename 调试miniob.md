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

`{`
    `"options": {`
        `"cwd": "${workspaceFolder}/build"`
    `},`
    `"tasks": [`
        `{`
            `"label": "cmake",`
            `"command": "cmake",`
            `"args": [`
                `"-DDEBUG=ON",`
                `".."`
            `]`
        `},`
        `{`
            `"label": "make",`
            `"command": "make",`
            `"args": [`
                `"-j",`
                `"4"`
            `]`
        `},`
        `{`
            `"label": "CMake Build",`
            `"dependsOn": [`
                `"cmake",`
                `"make"`
            `]`
        `}`
    `],`
    `"version": "2.0.0"`
`}`



3.在工程目录的.vscode目录下新建launch.json
 将以下内容复制到新创建的tasks.json文件中(如果新创建的文件中有内容，就先全部删除掉)。
`{
    // 使用 IntelliSense 了解相关属性。 
    // 悬停以查看现有属性的描述。
    // 欲了解更多信息，请访问: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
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
* program：该选项指编译出来的可执行文件的路径,本文中路径为"${workspaceFolder}/**build_debug**/bin/observer",之所以于官方文档不同，是因为使用命令**bash build.sh**编译项目时，会生成debug版的miniob，源文件会存储在build_debug目录下。
* request:该选项用于指定调试器连接到正在运行的目标程序的方式。
*  "request": "attach" 选项表示调试器将手动连接到正在运行的目标程序，而不是在启动时自动连接。这种方式适用于已经在运行的程序，或者需要手动触发调试器连接的情况。

# 开始调试工作
 因为我们选择attach方式进行调试，所以要先编译miniob，并启动它
 * 进入工程目录，执行 `bash build.sh`
 * 上述build命令会生成build_debug目录,进入该目录，执行命令 `./bin/observer -f ../etc/observer.ini -p 6789`，这会以监听6789端口的方式启动服务端程序。
 * 打开一个新的标签页,进入到build_debug,启动客户端程序:`./bin/obclient -p 6789`
 
![image](https://github.com/luooofan/miniob-2022/assets/53695503/895bbb60-ad49-47fd-b4aa-6164e1522720)
![image](https://github.com/luooofan/miniob-2022/assets/53695503/75e59a13-6684-4e42-89a8-1d8257e32cbe)
此时，服务器启动成功。
接下来我们调试一下`show tables;`这条sql。
将桌面切换回vscode，点击左侧菜单栏的run and debug(图标为一只虫子)按钮。
![image](https://github.com/luooofan/miniob-2022/assets/53695503/a8ecbcfe-0422-439f-9424-a492b45d97f8)
可以先将断点打在session_stage.cpp文件的135行处，如下图所示。
![image](https://github.com/luooofan/miniob-2022/assets/53695503/78ded198-3cca-4459-ac7d-0d2b08495b32)
接着启动调试，按照下图所示。
![image](https://github.com/luooofan/miniob-2022/assets/53695503/01e45d04-9620-4a28-801d-939efa3738ef)
点击箭头后会弹出一个窗口，在其中输入 observer，表示我们要attach到observer这个程序上。
![image](https://github.com/luooofan/miniob-2022/assets/53695503/ded42dc5-9c21-4f40-bcce-df6212e40bc6)
之后，如果出现下图中框中的内容，则表示没有错误发生.
![image](https://github.com/luooofan/miniob-2022/assets/53695503/fbe09636-13de-4641-bf86-f7f2bbc043bd)
接下来在客户端输入要调试的sql
![image](https://github.com/luooofan/miniob-2022/assets/53695503/2415af3c-2244-4baf-a935-c0289231b715)
程序会命中之前打的断点
![image](https://github.com/luooofan/miniob-2022/assets/53695503/7f39ab80-dc9f-4220-b17a-2f00bb751f49)

下图中是一些说明，大家可以试一试体会一下各个按钮的作用
![image](https://github.com/luooofan/miniob-2022/assets/53695503/3b559a4c-7bf1-4d88-a33c-fb07dcfba3d9)


如何查看当前变量的值呢？
![image](https://github.com/luooofan/miniob-2022/assets/53695503/0b38d2a3-cf49-4c4d-a467-290d97768008)
![image](https://github.com/luooofan/miniob-2022/assets/53695503/278ad4bf-c36d-447d-9bee-1882fae784ee)
# 常用的gdb命令
https://blog.csdn.net/Luckiers/article/details/124568399

如何在vscode中使用这些命令呢?
 在debug console中,要在命令前添加 -exec
 如果我们要使用next命令，则需要在debug console 中输入-exec next
![image](https://github.com/luooofan/miniob-2022/assets/53695503/610fb7cf-6e68-4eaa-9fc4-8cb32d3a104a)

# 调试core文件
如果代码中有空指针调用，则程序就会发生段错误挂掉。此时，系统会生成相应的core文件。core文件就是用来帮助我们找到是哪里发生了空指针调用的。
首先，我们需要修改一些配置，使得发生段错误时，系统可以为我们生成core文件。
使用vim命令，在家目录下的.bashrc文件中添加一条命令:`ulimit -c unlimited`

![image](https://github.com/luooofan/miniob-2022/assets/53695503/298c9933-7747-4e86-b07e-78c853fa94f9)
![image](https://github.com/luooofan/miniob-2022/assets/53695503/7fd31aa3-a936-4a1f-9d48-19898c277904)
执行 `source .bashrc`命令使修改生效。


![image](https://github.com/luooofan/miniob-2022/assets/53695503/0924ffdc-eb12-4dec-8060-d7dc4fe8340a)


core文件位于build_debug目录下，要调试core文件，需要进入到该目录，使用命令 `gdb bin/observer core`
![image](https://github.com/luooofan/miniob-2022/assets/53695503/bcc14d40-00ad-4ff3-bb13-b81a1fa86950)
这样我们就可以使用gdb命令来调试core文件了






