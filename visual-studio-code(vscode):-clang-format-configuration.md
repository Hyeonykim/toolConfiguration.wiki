# 1. Install clang-format

* [Manual to install clang-format](https://github.com/Hyeonykim/toolConfiguration/wiki/Install-clang-format)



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