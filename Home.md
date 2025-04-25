# MSTest

[#](https://learn.microsoft.com/zh-tw/dotnet/core/testing/unit-testing-with-mstest)


* [基本 MSTest 框架](https://github.com/daniel-qa/MSTest/wiki/%E5%9F%BA%E6%9C%AC-MSTest-%E6%A1%86%E6%9E%B6)


 在 VS Code 中除錯 MSTest 測試步驟：

🔖 在你想要的地方設斷點（直接點行號左邊就好）

* 建立 launch.json  (這個其實操作UI介面，就會幫你產生 launch.json)

點左側「執行與除錯」, 「建立 launch.json」,  選「.NET Core」。

然後你可以加一個專門除錯 test 的設定，例如：
```
{
  "name": "Debug MSTest",
  "type": "coreclr",
  "request": "launch",
  "program": "${workspaceFolder}/bin/Debug/net8.0/MyProject.Tests.dll",
  "args": [],
  "cwd": "${workspaceFolder}",
  "stopAtEntry": false,
  "console": "internalConsole"
}
```

* program 路徑要根據你的實際專案和 Target Framework（像是 net6.0、net8.0）調整。


▶️ 執行這個 Debug MSTest，VS Code 就會啟動測試程式並停在你設定的斷點！
