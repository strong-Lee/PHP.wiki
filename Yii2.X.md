## 基础－属性

由于 __get() 和 __set() 是在遍历所有成员变量，找不到匹配的成员变量时才被调用。 因此，其效率天生地低于使用成员变量的形式。在一些表示数据结构、数据集合等简单情况下，且不需读写控制等， 可以考虑使用成员变量作为属性，这样可以提高一点效率。

另外一个提高效率的小技巧就是：使用 $pro = $object->getPro() 来代替 $pro = $object->pro ， 用 $objcect->setPro($value) 来代替 $object->pro = $value 。 这在功能上是完全一样的效果，但是避免了使用 __get() 和 __set() ，相当于绕过了遍历的过程。

值得注意的是：

    由于自动调用 __get() __set() 的时机仅仅发生在访问不存在的成员变量时。 因此，如果定义了成员变量 public $title 那么，
    就算定义了 getTitle() setTitle() ， 他们也不会被调用。因为 $post->title 时，会直接指向该 pulic $title ， 
    __get() __set() 是不会被调用的。从根上就被切断了。
    
    由于PHP对于类方法不区分大小写，即大小写不敏感， $post->getTitle() 和 $post->gettitle() 是调用相同的函数。 
    因此， $post->title 和 $post->Title 是同一个属性。即属性名也是不区分大小写的。

    由于 __get() __set() 都是public的， 无论将 getTitle() setTitle() 声明为 public, private, protected， 
    都没有意义，外部同样都是可以访问。所以，所有的属性都是public的。

    由于 __get() __set() 都不是static的，因此，没有办法使用static 的属性。



