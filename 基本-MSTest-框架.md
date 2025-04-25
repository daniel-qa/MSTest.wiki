# 基本 MSTest 框架

```
namespace PlaywrightTestDemo;

[TestClass]
public sealed class Test1
{
    [TestMethod]
    public void TestMethod1()
    {
    }
}
```

* 加上一些驗證程式

```
[TestClass]
public sealed class Test1
{
    [TestMethod]
    public void TestMethod1()
    {
        // 測試 1 + 1 是否等於 2
        int result = 1 + 1;
        Assert.AreEqual(2, result, "1 + 1 should equal 2");
    }
}
```
