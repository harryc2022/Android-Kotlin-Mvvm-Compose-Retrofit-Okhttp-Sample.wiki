一般通过switch语句初始化对象方式：
```
Widget getMemoryAddress(int type) {
  Widget widget;  //对象索引 widget
  switch (type) {
    case 0:
      widget = Text("$type");
      break;
    case 1:
      widget = Text("$type");
      break;
    case 2:
      widget = Text("$type");
      break;
    default:
      widget = Container();
      break;
  }
  return widget;
}
```


简单的例子来说明先初始化一个默认对象来分析对象是否存在过多创建的问题
api：identityHashCode （内存实际地址）

```
bool testMemoryAddress(int type) {
  Widget widget = Container();  //对象索引 widget
  var firstIdentityCode = identityHashCode(widget); //始化化对象内存地址
  switch (type) {
    case 0:
      widget = Text("$type");
      break;
    case 1:
      widget = Text("$type");
      break;
    case 2:
      widget = Text("$type");
      break;
    default:
      widget = Container();
      break;
  }
  var resultIdentityCode = identityHashCode(widget); //索引指向对象的内存地址
  print("泄漏测试***** 初始化内存地址：$firstIdentityCode , 结果内存地址$resultIdentityCode,"
      "对象地址是否相同：${resultIdentityCode==firstIdentityCode}");
  return firstIdentityCode == resultIdentityCode;
}

void testMain() async{
  List<int> types = [0,1,2,0,2,1];
  int leakageCount = 0;
  int unLeakageCount = 0;
  for (var value in types) {
    var testResult = testMemoryAddress(value);
    if(testResult){
      unLeakageCount++;
    }else{
      leakageCount++;
    }
  }
  print("泄漏测试***** 测试执行${types.length}次，存在多余对象${leakageCount}次 ，单对象次数：${unLeakageCount}");
}
```

调用测试
```
void main() async {
  testMain();
  ...
}
```


```
I/flutter (19088): 泄漏测试***** 初始化内存地址：115180186 , 结果内存地址181144031,对象地址是否相同：false
I/flutter (19088): 泄漏测试***** 初始化内存地址：347474143 , 结果内存地址510930577,对象地址是否相同：false
I/flutter (19088): 泄漏测试***** 初始化内存地址：533863261 , 结果内存地址1023450653,对象地址是否相同：false
I/flutter (19088): 泄漏测试***** 初始化内存地址：630564933 , 结果内存地址62586132,对象地址是否相同：false
I/flutter (19088): 泄漏测试***** 初始化内存地址：232689492 , 结果内存地址1003017051,对象地址是否相同：false
I/flutter (19088): 泄漏测试***** 初始化内存地址：630654093 , 结果内存地址257194440,对象地址是否相同：false
I/flutter (19088): 泄漏测试***** 测试执行6次，存在多余对象6次 ，单对象次数：0
```