# 1. Install clang-format executable by npm or apt
* ## In case of windows use npm
    ```
    C:\Users\username>npm install -g clang-format
    C:\Users\username\AppData\Roaming\npm\git-clang-format -> C:\Users\username\AppData\Roaming\npm\node_modules\clang-format\bin\git-clang-format
    C:\Users\username\AppData\Roaming\npm\clang-format -> C:\Users\username\AppData\Roaming\npm\node_modules\clang- 
    format\index.jsC:\Users\username\AppData\Roaming\npm\check-clang-format -> C:\Users\username\AppData\Roaming\npm\node_modules\clang-format\bin\check-clang-format.js

    C:\Users\username>C:\Users\username\AppData\Roaming\npm\clang-format --version
    clang-format NPM version 1.8.0 at C:\Users\username\node_modules\clang-format\index.js
    clang-format version 15.0.0 (https://github.com/llvm/llvm-project.git 596752863e27e6b4b89e34ecfcf5317a5bf46b52)
    ```
* ## In case of ubuntu use npm or apt
    * Use npm
    ```
    $ npm install -g clang-format
    added 19 packages, and audited 20 packages in 569ms

    4 packages are looking for funding
      run `npm fund` for details

    found 0 vulnerabilities

    $ npm list -g
    /home/username/.node/lib
    └── clang-format@1.8.0

    $ ls /home/username/.node/lib/node_modules/clang-format/bin/linux_x64/clang-format 
    /home/username/.node/lib/node_modules/clang-format/bin/linux_x64/clang-format

    $ /home/username/.node/lib/node_modules/clang-format/bin/linux_x64/clang-format --version
    clang-format version 15.0.0 (https://github.com/llvm/llvm-project.git 596752863e27e6b4b89e34ecfcf5317a5bf46b52)
    ```
    * Use apt
    ```
    $ sudo apt-get install clang-format -y
    Reading package lists... Done
    Building dependency tree... Done
    Reading state information... Done
    The following additional packages will be installed:
      clang-format-14 libbsd0 libclang-cpp14 libedit2 libexpat1 libicu70 libllvm14 libmd0 libmpdec3 libpython3-stdlib libpython3.10-minimal libpython3.10-stdlib libreadline8
      libsqlite3-0 libxml2 media-types python3 python3-minimal python3.10 python3.10-minimal readline-common
    Suggested packages:
      python3-doc python3-tk python3-venv python3.10-venv python3.10-doc binutils binfmt-support readline-doc
    The following NEW packages will be installed:
      clang-format clang-format-14 libbsd0 libclang-cpp14 libedit2 libexpat1 libicu70 libllvm14 libmd0 libmpdec3 libpython3-stdlib libpython3.10-minimal libpython3.10-stdlib
      libreadline8 libsqlite3-0 libxml2 media-types python3 python3-minimal python3.10 python3.10-minimal readline-common
    0 upgraded, 22 newly installed, 0 to remove and 5 not upgraded.
    Need to get 36.1 MB/54.1 MB of archives.
    After this operation, 230 MB of additional disk space will be used.
    <snip>
    Setting up clang-format-14 (1:14.0.0-1ubuntu1) ...
    Setting up clang-format:amd64 (1:14.0-55~exp2) ...
    Processing triggers for libc-bin (2.35-0ubuntu3) ..

    $ which clang-format
    /usr/bin/clang-format

    $ clang-format --version
    clang-format version 10.0.0-4ubuntu1
    ```
    * Remember clang-format executable location, the path will use for "clang-format.executable" configuration

# 2. Install clang-format plugin from visual studio code

- Install clang-format plugin from visual studio code

    ![image](https://user-images.githubusercontent.com/11805096/174433114-b19ac478-c684-4fb8-8ec8-dffe4611135b.png)

# 3. Config vscode formatter and clang-format

- Open Setting Json

    ![image](https://user-images.githubusercontent.com/11805096/174439073-1f864c9e-3405-4fbd-9c7b-895cd57fd932.png)

    ![image](https://user-images.githubusercontent.com/11805096/174439147-01bd9a27-d0a9-4505-9774-9e5949aa5671.png)

- Append the following configuration

    ```
    {
        "editor.formatOnSave": true,
        "editor.formatOnSaveMode": "modifications",
        "[java]": {
            "editor.defaultFormatter": "mjohns.clang-format"
        },
        "clang-format.language.java.enable": true,
        "clang-format.language.java.style": "file",
        "clang-format.language.java.fallbackStyle": "none",
        "clang-format.executable.linux": "/usr/bin/clang-format",
        "clang-format.executable.windows": "C:\\Users\\username\\AppData\\Roaming\\npm\\clang-format",
    }
    ```

# 4. Save one of the following style to your project directory as ".clang-format"

* [chromium](https://github.com/Hyeonykim/toolConfiguration/blob/main/clang-format/chromium/.clang-format)
* [google](https://github.com/Hyeonykim/toolConfiguration/blob/main/clang-format/google/.clang-format)
* [llvm](https://github.com/Hyeonykim/toolConfiguration/blob/main/clang-format/llvm/.clang-format)
* [mozilla](https://github.com/Hyeonykim/toolConfiguration/blob/main/clang-format/mozilla/.clang-format)
* [webkit](https://github.com/Hyeonykim/toolConfiguration/blob/main/clang-format/webkit/.clang-format)

# 5. For Your Information
* Visual Studio Code Version

  ![image](https://user-images.githubusercontent.com/11805096/174420553-104693db-4849-4681-8bef-16c689032df3.png)
  |Version  |1.67.2 (user setup)                      |
  |:-------:|:----------------------------------------|
  |Commit   | c3511e6c69bb39013c4a4b7b9566ec1ca73fc4d5|
  |Date     | 2022-05-17T18:15:52.058Z                |
  |Electron | 17.4.1                                  |
  |Chromium | 98.0.4758.141                           |
  |Node.js  | 16.13.0                                 |
  |V8       | 9.8.177.13-electron.0                   |
  |OS       | Windows_NT x64 10.0.22000               |

* Recomend to use npm to install clang-format because the npm install newer version than apt