1 Java开发中的通用方法和准则
========================
### 建议1： 不要再常量和变量中出现易混淆的字母
包名全小写，类名全大写，常量全部大写并用下划线分隔，变量、函数采用驼峰命名法。
避免混淆`1`和字母`l`，`0`和字母`o`，在声明`long`类型时标志`l`尽量大写`L`
### 建议2：莫让常量蜕变成变量
常量是固定不变的，不能动态初始化。务必让常量的值在运行期保持不变。
### 建议3：三元操作符的类型务必一致
如：`i<100?90:100.0` 中的`90`会转换成`float`类型
### 建议4: 避免带有变长参数的方法重载
当同时存在变长参数重载函数和定长参数重载函数可供调用时，会优先选择定长参数。
### 建议5：别让null值和空值威胁到变长方法
```java
public class Client {
    public void methodA(String str, Integer... is){
    }
    public void methodA(String str, String... strs){
    }
    public static void main(String[] args){
        Client client = new Client();
        client.methodA("China", 0);
        client.methodA("China", "People");
        Client.methodA("China");
        client.methodA("China",null);
    }
}
```
错误提示：
> Client.java:10: 错误: 对methodA的引用不明确, Client中的方法 methodA(String,Integer...)和Client中的方法 methodA(String,String...)都匹配
Client.methodA("China");
^
Client.java:11: 错误: 对methodA的引用不明确, Client中的方法 methodA(String,Integer...)和Client中的方法 methodA(String,String...)都匹配
client.methodA("China",null);
^
Client.java:11: 警告: 最后一个参数使用了不准确的变量类型的 varargs 方法的非 varargs 调用;
client.methodA("China",null);
^

应该事先声明参数类型，这样才能正确的被调用。如：
```java
String str = null;
client.methodA("China",str);
```
### 建议6：覆写方法也循规蹈矩
覆写必须满足的几个条件：
- 重写方法不能缩小访问权限
- **参数列表必须与重写方法相同**
- 返回类型必须与被重写方法的相同或其子类
- 重写方法不能抛出新的异常或者超出父类方法的异常，但是可以抛出更少更有限的异常，甚至不抛异常。
*尽量避免子类重写方法时在父类基础上增加不定长参数列表。*

### 建议7：警惕自增的陷阱
```java
public class Client {
    public static void main(String[] args){
        int count = 0;
        for(int i=0; i<10; i++){
            count = count ++;   // => count++
        }
        System.out.println(count); // 0
    }
}
```

### 建议8：不要让旧语法困扰你
尽量避免使用Java中弃置的语法。

### 建议9：少用静态导入
静态导入会使程序更难阅读，更难维护。静态导入后，代码中就不用再写类名了。
```java
import static java.lang.Math.PI;
public class MathUtils {
    public static double calCircleArea(double r) {
        return PI * r * r;
    }
}
```

### 建议10：不要在本类中覆盖静态导入的变量和方法
如果本类中的变量和方法与静态导入的相同时，本类中的会将静态导入的覆盖。

### 建议11：养成良好习惯，显式声明UID
类实现`Serializable`接口的目的是为了持久化，比如网络传输或本地存储，为系统的分布和异构部署提供先决条件  
JVM在反序列化时，会比较数据流中的serialVersionUID与类的serialVersionUID是否相同，如果相同则认为类没有发生变化
可以把数据流load为实例对象；如果不相同,为了保证类的一致性，JVM将会抛出InvalidClassException。

### 建议12：避免用序列化类在构造函数中为不变量赋值
由于JVM在反序列化时，类的构造函数不会被执行。那么不变量将不能在构造函数中及时更新。

### 建议13：避免为final变量复杂赋值
反序列化时final变量在以下情况不会被重新赋值
- 通过构造函数为final变量赋值
- 通过方法返回值为final变量赋值
- final修饰的属性不是基本类型(不是简单对象)

简单对象包括8个基本类型以及数组、字符串(字符串很复杂，不通过new关键字生成String对象的情况下，final变量的赋值与基本类型相同)，但是不能使用方法赋值。

### 建议14：使用序列化类的私有方法巧妙解决部分属性持久化问题
不需要持久化的属性可以加上`transient`关键字，但也并不是总是奏效

### 建议15：break万万不可忘
每个case后基本都要加上break，如果忘加可能造成很严重后果。
eclipse工具提示方法：  
依次点击 Performaces -> Java -> Compiler -> Error/Warnings -> Potential Programming problems,
然后修改'switch' case fall-through为error级别。
### 建议16：易变业务使用脚本语言编写

```java
public static void main(String[] args) throws Exception{
        //获得一个Javascript的执行引擎
        ScriptEngine engine = new ScriptEngineManager().getEngineByName("javascript");
        //建立上下文变量
        Bindings bind = engine.createBindings();
        bind.put("factor", 1);
        //绑定上下文，作用域是当前引擎范围
        engine.setBindings(bind, ScriptContext.ENGINE_SCOPE);
        Scanner input = new Scanner(System.in);
        while( input.hasNextInt()){
            int first = input.nextInt();
            int sec = input.nextInt();
            System.out.println("输入参数是:" + first + "," + sec);
            //执行js代码
            engine.eval(new FileReader("C:\\model.js"));
            //是否可调用方法
            if(engine instanceof Invocable){
                Invocable in = (Invocable) engine;
                //执行js中的函数
                Double result = (Double)in.invokeFunction("formula", first, sec);
                System.out.println("运算结果是:" + result.intValue() );
            }
       }
}
```
仅仅修改脚本函数即可产生不同的结果。这就是脚本语言对系统最有利的地方：可以随时发布而不用重新部署。

### 建议17：慎用动态编译
我们可以使用`JavaCompiler`来实现类文件的动态编译。但是实际项目中不常用，即使真的需要动态编译也可以使用JRuby，Groovy等脚本语言。
### 建议18：避免instanceof非预期结果
`instanceof`只能用于对象的判断，不能用于*基本类型*的判断。
` 'A' instanceof Character`将会编译不通过。

### 建议19：断言绝对不是鸡肋
在防御式编程中经常会用到断言(Assertion)对参数和环境做出判断，避免程序不当的输入或错误的环境而产生逻辑异常。
`assert`语法的两个特性:
- assert默认不启用
- assert抛出的异常AssertionError是继承自Error的

assert在以下两种情况不可使用:
- 在对外公开的方法中。
- 在执行逻辑代码的情况

### 建议20：不要只替换一个类
在我们通常定义的常量接口类中对于final修饰的基本类型和String类型，编译器会认为它是稳定态的，所以在编译时就直接把值编译到字节码中了，避免了再运行期引用，以提高代码的执行效率。 
而对于final修饰的非基本类型，编译器认为他是非稳态的，在编译时建立的是引用关系。

