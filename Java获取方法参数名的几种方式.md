
## 1. 使用java8
自java8开始，可以直接通过反射得到方法的参数名。取代了之前如arg0、arg1 等无含义的参数名称。不过这样有个条件：你必须手动在编译时开启-parameters 参数，否则还是获取不到。
```
import java.lang.reflect.Method;
import java.lang.reflect.Parameter;

/**
 * @author Ricky Fung
 */
public class TestParam {

    public static void main(String[] args) {
        Method[] methods = TestParam.class.getDeclaredMethods();
        for(Method method : methods) {
            System.out.println("method:"+method.getName());
            Parameter[] params = method.getParameters();
            for(Parameter p:params) {
                System.out.println("type:"+p.getType()+"-"+p.getName());
            }
        }
    }

    public void hi(String msg) {

    }
    public String echo(int loop, String msg) {
        return null;
    }
}
```


