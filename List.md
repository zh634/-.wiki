# List
ArraryList只能存储对象，作用就像c++中的ventor(容器)；


##使用
                        List 是一个接口，不能被实例化
List a=new ArrayList(); a是他的引用 

        则a拥有List的所有属性和方法，不会拥有其实现类ArrayList的独有的属性和方法。 

        如果List与ArrayList中有相同的属性(如int i),有相同的方法(如void f()), 

        则a.i是调用了List中的i 

        a.f()是调用了ArrayList中的f(); 
## 为什么这样写

问题就在于List接口有多个实现类，现在你用的是ArrayList，也许哪一天你需要换成其它的实现类，如 

LinkedList或者Vector等等，这时你只要改变这一行就行了： List list = new LinkedList(); 其它使用了list地方的代码根本不需要改动。 