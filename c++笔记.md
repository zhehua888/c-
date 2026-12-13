# 									c++基础笔记

## 1.一二级指针的转换：

```c++
		//总结const和指针的类型转换公式：
		//一级指针
		int*  <=  const int*	是错误的!
		const int*	<= int*		是可以的!
        //二级指针
		int** <= const int**	是错误的!
		const int** <= int**	是错误的!
		int** <= int *const*	是错误的!
		int*const* <= int**		是可以的!
```

## 2.C++的引用

### 		1）引用和指针的区别？

1. 引用是一种更安全的指针
1. 引用是必须初始化的，指针可以不初始化
2. 引用只有一级引用，没有多级引用；指针可以有一级指针，也可以有多级指针
3. 定义一个引用变量，和定义一个指针变量，其汇编指令是一模一样的；通过引用变量修改所引用内存的值，和通过指针解引用修改指针指向的内存的值，其底层指令也是一模一样的

### 		2）左值引用和右值引用：

​		**右值引用**

​		1.int &&c =20；专门用来引用右值类型，指令上，可以自动产生临时量，然后直接引用临时量 C = 40;
​				2.值引用变量本身是一个左值，只能用左值引用来引用它
​				3.不能用一个右值引用变量，来引用一个左值

​		**左值引用**

​		int a =10；//左值，它有内存，有名字，值可以修改的

```c++
#include <iostream>
using namespace std;



int main()
{
    int a = 10;
    int &b =a;//左值：有内存、有名字右值：没名字(临时量)
    //int &&c = a；// 无法将左值绑定到右值引用
    /* int tmp = 20;
    const int &c = tmp;
    */
    const int &c = 20;// 不能用左值引用绑定一个右值
    /*
    int tmp = 20;
    int &&d = tmp;
    */
    int &&d = 20;//可以把一个右值绑定到一个右值引用上
    int &f = d; // 一个右值引用变量，本身是一个左值
    return 0;
}
```



## 3.const, 一级指针， 引用的结合引用

```c++
		//int a = 10;
		//int *p = &a;
		//const int *&q = p;
		//const int **q = &p; //		const int** <= int**
```

## 4.c++ new\malloc，delete\free 区别

​		**malloc和free, 称作C的库函数**
​				**new和delete, 称作运算符**

### 		1）new和mal1oc的区别是什么？delete和free的区别是什么？

```c++
		//malloc
		int *p = (int*)malloc(sizeof(int));
        if (p == nullptr)
            return -1;
        *p = 20;
        free(p);
	
		//new
		int *p1 = new int(20);
		delete p1;


		int *q = (int*)malloc(sizeof(int) * 20);
        if (q == nullptr)
        return -1;
        free(q);

        //int *q1 = new int[20];
        int *q1 = new int[20]();
        delete[]q1;
```

​	1.new不仅可以做内存开辟，还可以做内存初始化操作
​			2.malloc开辟内存失败，是通过返回值和nullptr做比较；而new开辟内存失败，是通过抛出bad_alloc类型的异常来判断的。

### 		2）new有多少种？

```c++
  	    int *p1 = new int(20);
        int *p2 = mew (nothrow) int;
        const int *p3 = new const int(40);


        //定位new
        int data = 0;
        int *p4 = new (&data) int(50);
        cout << "data:" << data << endl;
```

## 5.C++的类

c++：类   		=》	实体的抽象类型

实体（属性、行为）  ->   ADT(abstract data type) 
              |
			对象                                 <- (实例化) 类（属性->成员变量   行为->成员方法）

**OOP语言的四大特征是什么？**
				抽象      封装/隐藏      继承      多态

​		类  ->  商品实体
​				访问限定符：public公有的	 private私有的 	protected保护的

**类的成员方法一经编译，所有的方法参数，都会加一个this指针，接收
		调用该方法的对象的地址**

## 6.浅拷贝与深拷贝：

深浅拷贝是面试经典问题，也是常见的一个坑

浅拷贝：简单的赋值拷贝操作

深拷贝：在堆区重新申请空间，进行拷贝操作



**对象默认的拷贝构造是做内存的数据拷贝**
		**关键是对象如果占用外部资源，那么浅拷贝就出现问题了！**

## 7.类的初始化列表：

成员变量的初始化和它们定义的顺序有关,和构造函数初始化列表中出现的先后顺序无关!

## 8.类的各种成员：

**static成员变量一定要在类外进行定义并且初始化**

普通的成员方法 	=>	 编译器会添加一个this形参变量
1. 属于类的作用域
2. 调用该方法时,需要依赖一个对象(常对象是无法调用的         实参:const CGoods*
3. 可以任意访问对象的私有成员                  protected继承 public private 

static静态成员方法=>不会生成this形参

1. 属于类的作用域
2. 用类名作用域来调用方法
3. 可以任意访问对象的私有成员,仅限于不依赖对象的成员(只能调用其它的static静态成员)

const常成员方法  =>  const CGoodsI*this

1. 属于类的作用域
2. 调用依赖一个对象,普通对象或者常对象都可以
3. 可以任意访问对象的私有成员,但是只能读,而不能写



## 9.函数模板：

函数模板：写代码的“模具”，用 `template` 定义，类型暂用 `T` 代替
		模板的实例化：编译器根据模板**生成具体函数代码**的过程
		模板函数：实例化后**真正生成的函数**

模板类型参数：typename/calss
		模板非类型参数:传常量值（如 `int N`），必须编译期确定

模板的实参推演 => 可以根据用户传入的实参的类型，来推导出模板类型参数类型

模板的特例化(专用化):
		模板函数、模板的特例化、非模板函数的重载关系



## 10.vector类模板

### 	1).空间配置器实现的类模板vector

```c++
#include <iostream>

template <typename T>
struct Allocator
{
    //内存开辟
    T* allocate(size_t size)
    {
        return (T*)malloc(sizeof(T) * size);
    }
    //内存的释放
    void deallocate(void *p)
    {
        free(p);
    }
    //负责对象的构造
    void construct(T *p , const T &val)
    {
        new (p) T(val);
    }
    //负责对象的析构
    void destroy(T *p)
    {
        p->~T();
    }
};

template <typename T , typename Alloc = Allocator<T>>
class Vector
{
public:
    Vector(const int size = 20)
    //    : _first(new T[size])
    //    , _last(_first)
     //   , _end(_first + size)
        //, _allocator(alloc)
    {
        // 需要把内存开辟和对象构造分开处理
        _first = _allocator.allocate(size);
        _last = _first;
        _end = _first + size;
    }

    Vector(const Vector<T> &p)
    {
        int size = p._end - p._first;
        //_first = new T[size];

        _first = _allocator.allocate(size);
        int len = p._last - p._first;
        for(int i=0;i<len;i++)
        {
            //_first[i] = p._first[i];
            _allocator.constryct(_first + i , p._first[i]);
        }
        _last = _first + len;
        _end = _first + size;
    }
    Vector<T>& operator=(const Vector<T> &p)
    {
        if(this == &p) return *this;
        //delete []_first;
        for(T *p = _first;p!=_last;p++)
        {
            _allocator.destroy(p);  //把_first指针指向的有效元素进行析构
        }
        _allocator.deallocate(_first);

         int size = p._end - p._first;
        //_first = new T[size];

        _first = _allocator.allocate(size);
        int len = p._last - p._first;
        for(int i=0;i<len;i++)
        {
            //_first[i] = p._first[i];
            _allocator.construct(_first + i , p._first[i]);
        }
        _last = _first + len;
        _end = _first + size;
        return *this;
    }

    void push_back(const T &val)
    {
        if(full()) return;
        //*_last++ = val;
        _allocator.construct(_last , val);
        _last++;
    }

    void pop_back()
    {
        if(empty()) return;
        //_last--;
        _allocator.destroy(--_last);
    }
    const T& front() const
    {
        return *_first;
    }
    const T& back() const
    {
        return *(_last-1);
    }
    bool full()const { return _last == _end; }
    bool empty()const { return _first == _last; }
    int size() const { return _last - _first; } 
    ~Vector()
    {
        //delete []_first;
        for(T *p = _first;p!=_last;p++)
        {
            _allocator.destroy(p);  //把_first指针指向的有效元素进行析构
        }
        _allocator.deallocate(_first);
        _first = _last = _end = nullptr;
    }
private:
    T *_first;
    T *_last;
    T *_end;
    Alloc _allocator;   //定义容器的空间配置器对象

    void expend()
    {
        int size = _end - _first;
        //T *ptmp = new T[2 * size];
        T *ptmp = _allocator.allocate(size * 2);
        for (int i = 0; i < size; i++)
        {
            _allocator.construct(ptmp+i , _first[i]);


            //ptmp[i] = _first[i];
        }
        //delete[]_first;
        for(T *p = _first ; p != _last ;p++)
        {
            _allocator.destroy(p);
        }
        _allocator.deallocate(_first);
        _first = ptmp;
        _last = _first + size;
        _end = _first + 2 * size;
    }
};

class Test
{
public:
    Test() { std::cout << "Test()" << std::endl; }
    ~Test() { std::cout << "~Test()" << std::endl; }
    Test(const Test&) { std::cout<<"Test(const Test&)"<<"\n"; }
};


int main()
{
    Test t1,t2,t3;
    std::cout<<"---------"<<"\n";
    Vector<Test> v;
    v.push_back(t1);
    v.push_back(t2);
    v.push_back(t3);
    std::cout<<"---------"<<"\n";
    v.pop_back();
    std::cout<<"---------"<<"\n";
    return 0;
}
```

### 	2).空间配置器和迭代器实现的类模板vector

```c++
#include <iostream>

template <typename T>
struct Allocator
{
    //内存开辟
    T* allocate(size_t size)
    {
        return (T*)malloc(sizeof(T) * size);
    }
    //内存的释放
    void deallocate(void *p)
    {
        free(p);
    }
    //负责对象的构造
    void construct(T *p , const T &val)
    {
        new (p) T(val);
    }
    //负责对象的析构
    void destroy(T *p)
    {
        p->~T();
    }
};

template <typename T , typename Alloc = Allocator<T>>
class Vector
{
public:
    Vector(const int size = 20)
    //    : _first(new T[size])
    //    , _last(_first)
     //   , _end(_first + size)
        //, _allocator(alloc)
    {
        // 需要把内存开辟和对象构造分开处理
        _first = _allocator.allocate(size);
        _last = _first;
        _end = _first + size;
    }

    Vector(const Vector<T> &p)
    {
        int size = p._end - p._first;
        //_first = new T[size];

        _first = _allocator.allocate(size);
        int len = p._last - p._first;
        for(int i=0;i<len;i++)
        {
            //_first[i] = p._first[i];
            _allocator.constryct(_first + i , p._first[i]);
        }
        _last = _first + len;
        _end = _first + size;
    }
    Vector<T>& operator=(const Vector<T> &p)
    {
        if(this == &p) return *this;
        //delete []_first;
        for(T *p = _first;p!=_last;p++)
        {
            _allocator.destroy(p);  //把_first指针指向的有效元素进行析构
        }
        _allocator.deallocate(_first);

         int size = p._end - p._first;
        //_first = new T[size];

        _first = _allocator.allocate(size);
        int len = p._last - p._first;
        for(int i=0;i<len;i++)
        {
            //_first[i] = p._first[i];
            _allocator.construct(_first + i , p._first[i]);
        }
        _last = _first + len;
        _end = _first + size;
        return *this;
    }

    void push_back(const T &val)
    {
        if(full()) return;
        //*_last++ = val;
        _allocator.construct(_last , val);
        _last++;
    }

    void pop_back()
    {
        if(empty()) return;
        //_last--;
        _allocator.destroy(--_last);
    }
    const T& front() const
    {
        return *_first;
    }
    const T& back() const
    {
        return *(_last-1);
    }
    bool full()const { return _last == _end; }
    bool empty()const { return _first == _last; }
    int size() const { return _last - _first; } 

    T& operator[](int index)
    {
        if(index < 0 || index >= size())
        {
            throw "OutOfRangeException";
        }
        return _first[index];
    }

    //迭代器一般实现为容器的嵌套类型
    class iterator
    {
    public:
        iterator(T* p = nullptr) : _p(p)
        {}
        bool operator!=(const iterator &it) const
        {
            return _p != it._p;
        }
        void operator++()
        {
            _p++;
        }
        T& operator*()
        {
            return *_p;
        }
        const T& operator*() const
        {
            return *_p;
        }
    private:
        T *_p;
    };

    //提供begin()和end();
    iterator begin() { return iterator(_first); }
    iterator end() { return iterator(_last); }





    ~Vector()
    {
        //delete []_first;
        for(T *p = _first;p!=_last;p++)
        {
            _allocator.destroy(p);  //把_first指针指向的有效元素进行析构
        }
        _allocator.deallocate(_first);
        _first = _last = _end = nullptr;
    }
private:
    T *_first;
    T *_last;
    T *_end;
    Alloc _allocator;   //定义容器的空间配置器对象

    void expend()
    {
        int size = _end - _first;
        //T *ptmp = new T[2 * size];
        T *ptmp = _allocator.allocate(size * 2);
        for (int i = 0; i < size; i++)
        {
            _allocator.construct(ptmp+i , _first[i]);


            //ptmp[i] = _first[i];
        }
        //delete[]_first;
        for(T *p = _first ; p != _last ;p++)
        {
            _allocator.destroy(p);
        }
        _allocator.deallocate(_first);
        _first = ptmp;
        _last = _first + size;
        _end = _first + 2 * size;
    }
};

class Test
{
public:
    Test() { std::cout << "Test()" << std::endl; }
    ~Test() { std::cout << "~Test()" << std::endl; }
    Test(const Test&) { std::cout<<"Test(const Test&)"<<"\n"; }
};


int main()
{
    Vector<int> v1;
    srand(time(NULL));
    for(int i=0;i<=10;i++)
    {
        v1.push_back(rand() % 100);
    }
    //1.
    int size = v1.size();
    for(int i=0;i<size;i++)
    {
        std::cout<<v1[i]<<" ";
    }
    std::cout<<"\n";

    //2.
    auto it = v1.begin();
    for( ;it != v1.end();++it)
    {
        std::cout<<*it<<" ";
    }
    std::cout<<"\n";

    //3.
    for(auto i : v1)
    {
        std::cout<<i<<" ";
    }
    std::cout<<"\n";
}
```



## 11.c++的运算符重载：

```c++
#include <iostream>

class CComplex
{
public:
    CComplex(int r = 0,int i = 0)
        :mreal(r) , mimage(i)
        {}

    // CComplex operator+(const CComplex &p)
    // {
    //     // CComplex tmp;
    //     // tmp.mreal = this->mreal + p.mreal;
    //     // tmp.mimage = this->mimage + p.mimage;
    //     // return tmp;
    //     return CComplex(this->mreal+p.mreal,this->mimage+p.mimage);
    // }
    void show()
    {
        std::cout<<mreal<<"+"<<mimage<<"i"<<"\n";
    }
    CComplex operator++(int)
    {
        // CComplex tmp = *this;
        // mreal++;
        // mimage++;
        // return tmp;
        return CComplex(this->mreal++,this->mimage++);
    }
    CComplex& operator++()
    {
        mreal++;
        mimage++;
        return *this;
    }
    void operator+=(const CComplex &p)
    {
        mreal += p.mreal;
        mimage += p.mimage;
    }
private:
    int mreal;
    int mimage;
    friend CComplex operator+(const CComplex &p , const CComplex &q);
    friend std::ostream& operator<<(std::ostream &out,const CComplex &p);
    friend std::istream& operator>>(std::istream &in, CComplex &src);
};


CComplex operator+(const CComplex &p , const CComplex &q)
{
    return CComplex(p.mreal+q.mreal,p.mimage+q.mimage);
}

std::ostream& operator<<(std::ostream &out,const CComplex &p)
{
    out<<p.mreal<<"+"<<p.mimage<<"i"<<"\n";
    return out;
}
std::istream& operator>>(std::istream &in, CComplex &src)
{
    in >> src.mreal >> src.mimage;
    return in;
}
int main()
{
    CComplex comp1(10,10);
    CComplex comp2(20,20);

    CComplex comp3 = comp1 + comp2;
    comp3.show();
    CComplex comp4 = comp1 + 20;
    comp4.show();
    // 编译器做对象运算的时候，会调用对象的运算符重载函数（优先调用成员方法）；如果没有成员方法
    // ，就在全局作用域找合适的运算符重载函数
    CComplex comp5 = 30 + comp1;
    comp5.show();
    comp5 = comp1++;
    comp1.show();
    comp5.show();
    comp5 = ++comp1;
    comp1.show();
    comp5.show();

    comp1 += comp2;
    comp1.show();

    std::cout<<comp1<<"\n";
    return 0;
}
```

##  12.string类：

### 	1).类的实现：

```c++
#include <iostream>
#include <cstring>

//实现一个string类
class String
{
public:
    String(const char *p = nullptr)
    {
        if(p != nullptr) 
        {
            _pstr = new char[strlen(p) + 1];
            strcpy(_pstr , p);
        }
        else 
        {
            _pstr = new char[1];
            *_pstr = '\0';
        }
    }
    String(const String &p)
    {
        _pstr = new char[strlen(p._pstr) + 1];
        strcpy(_pstr , p._pstr);
    }
    String(char *p,bool)
    {
        _pstr = p;
    }
    String &operator=(const String &p)
    {
        if(this == &p) return *this;
        delete []_pstr;
        _pstr = new char[strlen(p._pstr) + 1];
        strcpy(_pstr , p._pstr);

        return *this;
    }
    bool operator>(const String &p) const
    {
        return strcmp(this->_pstr,p._pstr) > 0;
    }
    bool operator<(const String &p) const
    {
        return strcmp(this->_pstr,p._pstr) < 0;
    }
    bool operator==(const String &p) const
    {
        return strcmp(this->_pstr,p._pstr) == 0;
    }
    int length() const
    {
        return strlen(_pstr);
    }
    char& operator[](int i)
    {
        return _pstr[i];
    }
    const char& operator[](int i) const
    {
        return _pstr[i];
    }
    const char* c_str() const
    {
        return _pstr;
    }
    ~String()
    {
        delete []_pstr;
        _pstr = nullptr;
    }
private:
    char *_pstr;
    friend std::ostream &operator<<(std::ostream &out , const String &p);
    friend String operator+(const String &p , const String &q);
};


String operator+(const String &p , const String &q)
{
    char *ptmp = new char[strlen(p._pstr) + strlen(q._pstr) + 1];
    strcpy(ptmp , p._pstr);
    strcat(ptmp , q._pstr);
    //效率低下 ，2次new
    // String tmp(ptmp);
    // delete []ptmp;
    // return tmp;
    return String(ptmp,true);
}

std::ostream &operator<<(std::ostream &out , const String &p)
{
    out<<p._pstr;
    return out;
}



int main()
{
    String str1;
    String str2 = "aaa"; // string(const char*)
    String str3 = "bbb";
    String str4 = str2 + str3;
    String str5 = str2 + "ccc";
    String str6 = "ddd" + str2;

    std::cout << "str6:" << str6 << std::endl;
    // bool operator>(const String &str)
    if (str5 > str6)
    {
        std::cout << str5 << " > " << str6 << std::endl;
    }
    else
    {
        std::cout << str5 << " < " << str6 << std::endl;
    }

    int len = str6.length();
    for (int i = 0; i < len; ++i)
    {
        //    char& str6.operator[](i)
        std::cout << str6[i] << " ";
    }
    std::cout << std::endl;

    // string -> char*
    char buf[1024] = { 0 };
    strcpy(buf, str6.c_str());
    std::cout << "buf:" << buf << std::endl;
    return 0;
}


```



### 	2).string字符串对象的迭代器iterator实现

迭代器的功能： **提供一种统一的方式，来透明地遍历容器**

```c++
#include <iostream>
#include <cstring>
//实现一个string类
class String
{
public:
    String(const char *p = nullptr)
    {
        if(p != nullptr) 
        {
            _pstr = new char[strlen(p) + 1];
            strcpy(_pstr , p);
        }
        else 
        {
            _pstr = new char[1];
            *_pstr = '\0';
        }
    }
    String(const String &p)
    {
        _pstr = new char[strlen(p._pstr) + 1];
        strcpy(_pstr , p._pstr);
    }
    String(char *p,bool)
    {
        _pstr = p;
    }
    String &operator=(const String &p)
    {
        if(this == &p) return *this;
        delete []_pstr;
        _pstr = new char[strlen(p._pstr) + 1];
        strcpy(_pstr , p._pstr);

        return *this;
    }
    bool operator>(const String &p) const
    {
        return strcmp(this->_pstr,p._pstr) > 0;
    }
    bool operator<(const String &p) const
    {
        return strcmp(this->_pstr,p._pstr) < 0;
    }
    bool operator==(const String &p) const
    {
        return strcmp(this->_pstr,p._pstr) == 0;
    }
    int length() const
    {
        return strlen(_pstr);
    }
    char& operator[](int i)
    {
        return _pstr[i];
    }
    const char& operator[](int i) const
    {
        return _pstr[i];
    }
    const char* c_str() const
    {
        return _pstr;
    }
    ~String()
    {
        delete []_pstr;
        _pstr = nullptr;
    }
    // 给String字符串类型提供迭代器的实现
    class iterator
    {
    public:
        iterator(char *p = nullptr) : _p(p)
        {}

        bool operator!=(const iterator &p)
        {
            return this->_p != p._p;
        }
        void operator++()
        {
            ++_p;
        }
        char& operator*()
        {
            return *_p;
        }
    private:
        char * _p;
    };

    // begin返回的是容器底层首元素的迭代器的表示
    iterator begin()
    {
        return iterator(_pstr);
    }
    // end返回的是容器末尾元素后继位置的迭代器的表示
    iterator end()
    {
        return iterator(_pstr + length());
    }




private:
    char *_pstr;
    friend std::ostream &operator<<(std::ostream &out , const String &p);
    friend String operator+(const String &p , const String &q);
};


String operator+(const String &p , const String &q)
{
    char *ptmp = new char[strlen(p._pstr) + strlen(q._pstr) + 1];
    strcpy(ptmp , p._pstr);
    strcat(ptmp , q._pstr);
    //效率低下 ，2次new
    // String tmp(ptmp);
    // delete []ptmp;
    // return tmp;
    return String(ptmp,true);
}

std::ostream &operator<<(std::ostream &out , const String &p)
{
    out<<p._pstr;
    return out;
}



int main()
{
    String s1 = "Hello World";
    //String::iterator it = s1.begin();
    auto it = s1.begin();
    for( ;it != s1.end();++it)
    {
        std::cout<<*it;
    }
    std::cout<<"\n";
    //底层还是迭代器便利
    for(auto i : s1)
    {
        std::cout<<i;
    }
    std::cout<<"\n";
    return 0;
}


```

## 13.什么是容器迭代起的失效问题：

### 1).迭代器为什么会失效？

a：当容器调用erase方法后，当前位置到容器末尾元素的所有的迭代器全部失效了
		b：当容器调用insert方法后，当前位置到容器末尾元素的所有的迭代器全部失效了
					迭代器依然有效 		迭代器全部失效
					首元素 -> 插入点/删除点 -> 末尾元素

c:insert来说，如果引起容器内存扩容
						原来容器的所有的迭代器就全部失效了
					首元素 -> 插入点/删除点 -> 末尾元素

### 2).迭代器失效后，怎么解决？

​	更新迭代器

```c++
#include <iostream>
#include <vector>

/*
迭代器的失效问题？
*/
int main()
{
    std::vector<int> vec;
    for (int i = 0; i < 20; ++i)
    {
        vec.push_back(rand() % 100 + 1);
    }

    for(int i : vec)
    {
        std::cout<<i<<" ";
    }
    std::cout<<"\n";
#if 0
    auto it = vec.begin();
    for( ;it != vec.end();)
    {
        // 迭代器失效的问题，第一次调用erase以后，迭代器it就失效了
        if(*it % 2 == 0)
        {
            it = vec.erase(it);
        }
        else ++it;

    }
#endif
    auto it = vec.begin();
    for (; it != vec.end(); ++it)
    {
        if (*it % 2 == 0)
        {
            vec.insert(it, *it-1);
            ++it;
        }
    }

    for(int i : vec)
    {
        std::cout<<i<<" ";
    }
    std::cout<<"\n";

#if 0 
// 给vec容器中所有的偶数前面添加一个小于偶数值1的数字
    auto it = vec.begin();
    for (; it != vec.end(); ++it)
    {
        if (*it % 2 == 0)
        {
            vec.insert(it, *it-1);
            //break;
        }
    }
#endif

//删除偶数
//迭代器不能边遍历，边删除
#if 0
    auto it = vec.begin();
    for( ;it != vec.end();++it)
    {
        // 迭代器失效的问题，第一次调用erase以后，迭代器it就失效了
        if(*it != 0)
        {
            vec.erase(it);
        }
       // break;
    }
#endif
    return 0;
}
```

### 3).vector容器解决迭代器失效：

```c++
#include <iostream>

template <typename T>
struct Allocator
{
    //内存开辟
    T* allocate(size_t size)
    {
        return (T*)malloc(sizeof(T) * size);
    }
    //内存的释放
    void deallocate(void *p)
    {
        free(p);
    }
    //负责对象的构造
    void construct(T *p , const T &val)
    {
        new (p) T(val);
    }
    //负责对象的析构
    void destroy(T *p)
    {
        p->~T();
    }
};

template <typename T , typename Alloc = Allocator<T>>
class Vector
{
public:
    Vector(const int size = 20)
    //    : _first(new T[size])
    //    , _last(_first)
     //   , _end(_first + size)
        //, _allocator(alloc)
    {
        // 需要把内存开辟和对象构造分开处理
        _first = _allocator.allocate(size);
        _last = _first;
        _end = _first + size;
    }

    Vector(const Vector<T> &p)
    {
        int size = p._end - p._first;
        //_first = new T[size];

        _first = _allocator.allocate(size);
        int len = p._last - p._first;
        for(int i=0;i<len;i++)
        {
            //_first[i] = p._first[i];
            _allocator.construct(_first + i , p._first[i]);
        }
        _last = _first + len;
        _end = _first + size;
    }
    Vector<T>& operator=(const Vector<T> &p)
    {
        if(this == &p) return *this;
        //delete []_first;
        for(T *p = _first;p!=_last;p++)
        {
            _allocator.destroy(p);  //把_first指针指向的有效元素进行析构
        }
        _allocator.deallocate(_first);

         int size = p._end - p._first;
        //_first = new T[size];

        _first = _allocator.allocate(size);
        int len = p._last - p._first;
        for(int i=0;i<len;i++)
        {
            //_first[i] = p._first[i];
            _allocator.construct(_first + i , p._first[i]);
        }
        _last = _first + len;
        _end = _first + size;
        return *this;
    }

    void push_back(const T &val)
    {
        if(full()) expend();
        //*_last++ = val;
        _allocator.construct(_last , val);
        _last++;
    }

    void pop_back()
    {
        if(empty()) return;
        verify(_last-1 , _last);

        // 不仅要把_last指针--，还需要析构删除的元素
        //_last--;
        _allocator.destroy(--_last);
    }
    const T& front() const
    {
        return *_first;
    }
    const T& back() const
    {
        return *(_last-1);
    }
    bool full()const { return _last == _end; }
    bool empty()const { return _first == _last; }
    int size() const { return _last - _first; } 

    T& operator[](int index)
    {
        if(index < 0 || index >= size())
        {
            throw "OutOfRangeException";
        }
        return _first[index];
    }

    //迭代器一般实现为容器的嵌套类型
    class iterator
    {
    public:
        friend class Vector<T, Alloc>;
        iterator(Vector<T,Alloc> *_pvec = nullptr , T* p = nullptr) 
            : _p(p)
            , _pVec(_pvec)
        {
            Iterator_Base *itb = 
                    new Iterator_Base(this, _pVec->_head._next);
            _pVec->_head._next = itb;
        }
        bool operator!=(const iterator &it) const
        {
            if(_pVec == nullptr || _pVec != it._pVec)
            {
                throw "iterator incompatable";
            }
            return _p != it._p;
        }
        void operator++()
        {
            if(_pVec == nullptr)
            {
                throw "iterator invalid";
            }
            _p++;
        }
        T& operator*()
        {
            if(_pVec == nullptr)
            {
                throw "iterator invalid";
            }
            return *_p;
        }
        const T& operator*() const
        {
            if(_pVec == nullptr)
            {
                throw "iterator invalid";
            }
            return *_p;
        }
    private:
        T *_p;
        //给迭代器提供一个当前容器的指针，使迭代器可以知道是哪个容器
        Vector<T,Alloc> * _pVec;
    };

    //提供begin()和end();
    iterator begin() { return iterator(this,_first); }
    iterator end() { return iterator(this,_last); }

//检查迭代器失效
    void verify(T *first , T *last)
    {
        Iterator_Base *pre = &this->_head;
        Iterator_Base *it = this->_head._next;
        while(it != nullptr)
        {
            if(it->_cur->_p >= first && it->_cur->_p <= last)
            {
                //迭代器失效，把iterator持有的容器指针置nullptr
                it->_cur->_pVec = nullptr;
                //删除当前迭代器节点,继续判断后边的迭代器节点是否失效
                pre->_next = it->_next;
                delete it;
                it = pre->_next;
            }
            else
            {
                pre = it;
                it = it->_next;
            }
        }
    }

    iterator insert(iterator it , const T &val)
    {
        //1.不考虑扩容 verify(_first - 1,_last)
        //2.不考虑it._ptr的指针合法性

        verify(it._p-1 , _last);
        T *p = _last;
        while(p > it._p)
        {
            _allocator.construct(p , *(p-1));
            _allocator.destroy(p-1);
            p--;
        }
        _allocator.construct(p , val);
        _last++;
        return iterator(this , p);

    }

    iterator erase(iterator it)
    {
        verify(it._p-1 , _last);
        T *p = it._p;
        while(p < _last - 1)
        {
            _allocator.destroy(p);
            _allocator.construct(p , *(p+1));
            p++;
        }
        _allocator.destroy(p);
        _last--; 
        return iterator(this , it._p);
    }


    ~Vector()
    {
        //delete []_first;
        for(T *p = _first;p!=_last;p++)
        {
            _allocator.destroy(p);  //把_first指针指向的有效元素进行析构
        }
        _allocator.deallocate(_first);
        _first = _last = _end = nullptr;
    }
private:
    T *_first;
    T *_last;
    T *_end;
    Alloc _allocator;   //定义容器的空间配置器对象

    // 容器迭代器失效增加代码
    struct Iterator_Base
    {
        Iterator_Base(iterator *c=nullptr, Iterator_Base *n=nullptr)
            : _cur(c), _next(n) {}
        iterator *_cur;
        Iterator_Base *_next;
    };
    Iterator_Base _head;

    void expend()
    {
        int size = _end - _first;
        //T *ptmp = new T[2 * size];
        T *ptmp = _allocator.allocate(size * 2);
        for (int i = 0; i < size; i++)
        {
            _allocator.construct(ptmp+i , _first[i]);


            //ptmp[i] = _first[i];
        }

        verify(_first, _first + size); // 通知旧区间全部失效

        //delete[]_first;
        for(T *p = _first ; p != _last ;p++)
        {
            _allocator.destroy(p);
        }
        _allocator.deallocate(_first);
        _first = ptmp;
        _last = _first + size;
        _end = _first + 2 * size;
    }
};

class Test
{
public:
    Test() { std::cout << "Test()" << std::endl; }
    ~Test() { std::cout << "~Test()" << std::endl; }
    Test(const Test&) { std::cout<<"Test(const Test&)"<<"\n"; }
};


int main()
{
    Vector<int> v1(200);
    srand(time(NULL));
    for(int i=0;i<=10;i++)
    {
        v1.push_back(rand() % 100);
    }
    for (int v : v1)
    {
        std::cout << v << " ";
    }
    std::cout<<"\n";
#if 0
    auto it = v1.begin();
    for (; it != v1.end(); ++it)
    {
        if (*it % 2 == 0)
        {
            it = v1.insert(it, *it - 1);
            ++it;
        }
    }
#endif


    auto it = v1.begin();
    while (it != v1.end())
    {
        if (*it % 2 == 0)
        {
            // 迭代器失效的问题，第一次调用erase以后，迭代器it就失效了
            //v1.erase(it); // insert(it, val)   erase(it)
            it = v1.erase(it);
        }
        else
        {
            ++it;
        }
    }

    for (int v : v1)
    {
        std::cout << v << " ";
    }


#if 0
    auto it1 = v1.end();  
    //v1.pop_back();     // verify(_last-1, _last)
    auto it2 = v1.end();
    std::cout << (it1 != it2) << std::endl;
    std::cout<<"\n";
#endif
}
```

## 14.new和delete的实现：

​	**new -> operator new**
​			**delete -> operator delete**

### 		面经：

​	**new和delete能混用吗？C++为什么区分单个元素和数组的内存分配和释放呢？**

​		自定义的类类型，有析构函数，为了调用正确的析构函数，那么开辟对象数组的时候，
​				会多开辟4个字节，记录对象的个数

**`	new[]` 会偷偷多要空间**：它会在内存头部额外存一个“数组长度”的 Cookie（比如 8 字节），并连续调用 N 次构造函数。返回的指针是**越过** Cookie 的地址。

**`delete[]` 看本本干活**：它拿到指针后，往前退几个字节找到 Cookie，读出长度 N，然后老老实实调用 N 次析构函数，最后释放整块内存。

**如果 `delete p` 混用**：它不知道是数组，只调用 1 次析构函数，且试图从错误的地址释放内存，直接导致崩溃。



```c++
#include <iostream>

// 先调用operator new开辟内存空间、然后调用对象的构造函数（初始化）
void* operator new(size_t size)
{
    void *p = malloc(size);

    if(p == nullptr)
    {
        throw std::bad_alloc();
    }
    std::cout<<"operator new address"<<p<<"\n";
    return p;
}

// delete p; 调用p指向对象的析构函数、再调用operator delete释放内存空间
void operator delete(void *ptr)
{
    std::cout<<"operator delete addes"<<ptr<<"\n";
    free(ptr);

}

// void* operator new[](size_t size)
// {
//     void *p = malloc(size);

//     if(p == nullptr)
//     {
//         throw std::bad_alloc();
//     }
//     std::cout<<"operator new address"<<p<<"\n";
//     return p;
// }

// void operator delete[](void *ptr)
// {
//     std::cout<<"operator delete addes"<<ptr<<"\n";
//     free(ptr);

// }
int main()
{
    int *p = new int;
    int *q = new int[10];
    delete p;
    delete q;

    return 0;
}
```

## 15.简易对象池：

```c++
#include <iostream>


template <typename T>

class Queue
{
public:
    Queue()
    {
        _front = _rear = new QueueItem();
    }
    ~Queue()
    {
        QueueItem *cur = _front;
        while(cur != nullptr)
        {
            _front = _front->_pnext;
            delete cur;
            cur = _front;
        }
        _front = _rear = nullptr;
    }

    void push(const T &val)
    {
        QueueItem *p = new QueueItem(val);
        _rear->_pnext = p;
        _rear = p;
    }
    void pop()
    {
        if(empty()) return;
        QueueItem *p = _front->_pnext;
        _front->_pnext = p->_pnext;
        if(_front->_pnext == nullptr) _rear = _front;
        delete p;
    }
    T front() const
    {
        return _front->_pnext->_data;
    }
    bool empty() const
    {
        return _front == _rear;
    }
private:
    struct QueueItem
    {
        QueueItem(T data = T()) 
            : _data(data)
            , _pnext(nullptr)
        {}
        void * operator new(size_t size)
        {
            (void)size;
            if(_itemPool == nullptr)
            {
                _itemPool = (QueueItem *)::new char[sizeof(QueueItem) * POOL_ITEM_SIZE];
                QueueItem *p = _itemPool;
                for( ;p < _itemPool + POOL_ITEM_SIZE - 1;++p)
                {
                    p->_pnext = p + 1;
                }
                p->_pnext = nullptr;
            }
            QueueItem *cur = _itemPool;
            _itemPool = _itemPool->_pnext;
            return cur;
        }
        void operator delete(void *ptr)
        {
            QueueItem *p = (QueueItem *)ptr;
            p->_pnext = _itemPool;
            _itemPool = p;
        }
        T _data;
        QueueItem *_pnext;
        static QueueItem *_itemPool;
        static const int POOL_ITEM_SIZE = 10000;
    };

    QueueItem *_front;      //队头
    QueueItem *_rear;       //队尾
};
template <typename T>
typename Queue<T>::QueueItem *Queue<T>
            ::QueueItem::_itemPool = nullptr;


int main()
{
    Queue<int> q;
    for(int i=0;i<10;i++)
    {
        q.push(rand() % 100 + 1);
        q.pop();
    }
    std::cout<<q.empty()<<"\n";
    // while(!q.empty())
    // {
    //     std::cout<<q.front()<<"\n";
    //     q.pop();
    // }
    // std::cout<<"\n";
    return 0;
}
```



## 16.继承的本质和原理

### 		1).继承的本质

1.可以做代码的复用 
		2.在基类中给所有派生类提供统一的虚函数接口，让派生类进行重写，然后就可以使用多态了

### 		2).类和类之间的关系：

​			组合：a part of..一部分的关系
​					继承:a kind of......一种的关系

### 		3).继承关系：

3) ![image-20261116152034502](C:\Users\zhang\AppData\Roaming\Typora\typora-user-images\image-20261116152034502.png)

1. **基类的 `private` 成员永远是不可见的**：无论你用哪种方式继承，基类的 `private` 成员在派生类中都无法直接访问（只能通过基类提供的 `public` 或 `protected` 成员函数去访问）。
2. **“就低不就高”原则**：派生类内部看到的权限，永远是 **`基类原本权限`** 和 **`继承方式`** 中**级别更低（限制更严）**的那一个。
3. 外部只能访问对象public的成员，protected和private的成员无法直接访问
4. 在继承结构中，派生类从基类可以继承过来private的成员，但是派生类却无法直接访问
5. protected和private的区别？在基类中定义的成员，想被派生类访问，但是不想被外部访问，
   那么在基类中，把相关成员定义成protected保护的；如果派生类和外部都不打算访问，那么
   在基类中，就把相关成员定义成private私有的。



### 		4）.默认的继承方式是什么?

​				要看派生类是用class定义的，还是struct定义的?
​						class定义派生类，默认继承方式就是private私有的
​						struct定义派生类，默认继承方式就是public私有的



## 17.派生类的构造过程

### 		1).派生类怎么初始化从基类继承来的成员变量呢?

​			**派生类从继承可以继承来所有的成员(变量和方法)，除过构造函数和析构函数**

​			答：通过调用基类相应的构造函数来初始化

### 		2).派生类从基类继承来的成员的初始化和清理由谁负责呢？

​			**派生类的构造函数和析构函数，负责初始化和清理派生类部分**

​			答：是由基类的构造和析构函数来负责

### 		3).派生类对象构造和析构的过程是: 

​			答：

​			1.派生类调用基类的构造函数，初始化从基类承来的成员
​					2.调用派生类自己的构造函数，初始化派生类自己特有的成员
​						.....派生类对象的作用域到期了
​					3.调用派生类的析构函数，释放派生类成员可能占用的外部资源（堆内存，文件)
​					4.调用基类的析构函数，释放派生类内存中，从基类继承来的成员可能占用的外部资源 (堆内存，						文件)



## 18.重载、覆盖（重写）、隐藏

1.重载关系

​	**一组函数要重载，必须处在同一个作用域当中；而且函数名字相同，参数列表不同**

2.隐藏的关系

​	**在继承结构当中，派生类的同名成员，把基类的同名成员给隐藏调用了**

3.覆盖关系：
			**基类和派生类的方法，返回值、函数名以及参数列表都相同，而且基类的方法是虚函数，**
			**那么派生类的方法就自动处理成虚函数，它们之间成为覆盖关系**

 

```c++
#include <iostream>

class Base 
{
public:
    Base(int date = 10) :ma(date)
    {
        std::cout<<"Base()"<<"\n";
    }
    void show() { std::cout << "Base::show()" << std::endl; }
    void show(int) { std::cout << "Base::show(int)" << std::endl; }
    ~Base()
    {
        std::cout<<"~Base()"<<"\n";
    }
protected:
    int ma;
};

class Derive : public Base
{
public:
    Derive(int date = 20) 
        : Base(date) 
        , mb(date)
    {
        std::cout<<"Derive()"<<"\n";
    }
        void show() { std::cout << "Derive::show()" << std::endl; }

    ~Derive()
    {
        std::cout<<"~Derive()"<<"\n";
    }
private:
    int mb;
};
int main()
{
    Base b;
    Derive d;

    // 基类对象b <- 派生类对象d        类型从下到上的转换  Y
    b = d;

    //派生类对象d <- 基类对象b         类型从上到下的转换  N
    // d = b;

    //基类指针（引用）<- 派生类对象     类型从下到上的转换  Y
    Base *pb = &d;

    //派生类指针 (引用) <- 基类对象     类型从上到下的转换  N
    Derive *pd = &b;  

    //总结：在继承结构中进行上下的类型转换，默认只支持从下到上的类型的转换
    return 0;
}
```





## 19.静态绑定和动态绑定

总结一:

静态绑定（早绑定）

编译阶段，根据指针 / 引用**声明类型**确定调用哪个函数，直接写死函数地址，汇编为 call 固定地址；不关		心指针实际指向的对象真实类型。

动态绑定（晚绑定）

编译阶段无法确定真实对象类型，不写死调用地址；运行时通过对象的 fvptr 找到虚表，查表取出对应虚		函数地址放入寄存器，汇编为 call 寄存器；由**对象实际类型**决定调用哪个函数。



一个类里面定义了虚函数，那么编译阶段，编译器给这个类类型产生一个唯一的vftable虚函数
		表，虚函数表中主要存储的内容就是RTTI指针（类型字符串）和虚函数的地址。 当程序运行时，每一张		虚函数表都会加载到内存的rodata区

总结二:
		一个类里面定义了虚函数，那么这个类定义的对象，其运行时，内存中开始部分，多存储一个
		vfptr虚函数指针，指向相应类型的虚函数表vftable。一个类型定义的n个对象，它们的vfptr指

向的都是同一张虚函数表

总结三:
		一个类里面虚函数的个数，不影响对象内存大小（一个vfptr)，影响的是虚函数表的大小

总结四:
		如果派生类中的方法，和基类继承来的某个方法，返回值、函数名、参数列表都相同，
		而且基类的方法是virtual虚函数，那么派生类的这个方法，自动处理成虚函数

总结五：

当基类的指针指向派生类时，如果基类里面没有虚函数成员，那么 RTTI 指针指向的就是基类字符，

反之，如果基类里面有虚函数成员，那么 RTTI 指针指向的就是派生类字符

总结六：



![image-20261117110850318](c++笔记.assets/image-20261117110850318-17948849374961.png)

![image-20261117112703799](c++笔记.assets/image-20261117112703799-17948860259052.png)



### 		

### 			1).问题一：哪些函数不能实现成虚函数?

​			虚函数的依赖:
​					1.虚函数能产生地址，存储在vftable当中
​					2.对象必须存在(vfptr -> vftable -> 虚函数地址)

​			构造函数
​					1.virtual+构造函数 No! 		构造函数还没有对象
​					2.构造函数中（调用的任何函数，都是静态绑定的）调用虚函数，也不会发生动态绑定

​			派生类对象构造过程 

​			1.先调用的是基类的构造函数

​			2.才调用派生类的构造函数 

​			static静态成员方法 NO! virtual + static

​			静态成员方法不需要对象调用

### 			2).问题二：什么时候把基类的析构函数必须实现成虚函数?

​			虚析构函数析构函数调用的时候，对象是存在的!

​			基类的指针（引用）指向堆上new出来的派生类对象的时候， delete pb(基类的指针)
​					它调用析构函数的时候，必须发生动态绑定，否则会导致派生类的析构函数无法调用

### 			3).是不是虚函数的调用一定是动态绑定？

​			在类的构造函数当中，调用虚函数，也是静态绑定（构造函数中调用其它函数（虚），不会发生					动态绑定，应为在构造函数时没有对象生成

​			如果不是通过指针或引用调用虚函数，那么就是静态绑定



## 20.如何解释多态：

1.静态（编译时期）的多态：函数重载、模板（函数模板和类模板)

```c++
		bool compare(int, int){)
        bool compare(double, double){)
        compare(10,20)； cal1 compare_int_int 	//在编译阶段就确定好调用的函数版本
		compare(10.5,20.5)； cal1 compare_douoble_double //在编译阶段就确定好调用的函数调用
            
        template<typename T>
        bool compare(T a, T b){)
        compare<int>(10, 20); => int 实例化一个 compare<int>
        compare(10.5, 20.5); => double 实例化一个 compare<double>
```

2.动态（运行时期）的多态
			在继承结构中，基类指针（引用）指向派生类对象，通过该指针（引用）调用同名覆盖方法（虚函			数），基类指针指向哪个派生类对象，就会调用哪个派生类对象的覆盖方法，称为多态。

​	多态底层是通过动态绑定来实现的，pbase->访问谁的vfptr->继续访问谁的vftable->当然调用的是对应			的派生类对象的方法了



## 22.继承多态常见笔试面试题分享:

本题通过手动交换对象头部的 vfptr，演示了 C++ 多态的底层实现（虚函数表），说明**多态调用取决于对象的 vfptr 而非静态类型**

```c++
class Animal
{
public:
    Animal(string name) :_name(name) {)
    //纯虚函数
    virtual void bark() = 0;
protected:
    string name;
};
    
//以下是动物实体类
class Cat : publicAnimal
{
public:
    Cat(string name) :Animal(name) {)
    void bark() { cout << name << " bark: miao miao!" << endl; 
};
                                    
class Dog : publicAnimal
{
public:
    Dog(string name) :Animal(name) {)
    void bark() { cout << _name << " bark: wang wang!" << endl; 
};
                                    
int main()
{
    Animal *p1 = new Cat("加菲猫");	// vfptr -> Dog vftable
    Animal *p2 = new Dog("二哈");		//vfptr -> Cat t vftable
    
    int *p11 = (int*)p1;
    int *p22 = (int*)p2;
    
    int tmp = p11[0]; 		//p11[0]访问的就是Cat的前4个字节
    p11[0] = p22[0];		//p22[0]访问的就是Dog的前4个字节
    p22[0] = tmp;
    
    p1->bark;		// p1 -> Cat vfptr -> Dog vftable bark
    p2->bark();		// p2 -> Dog vfptr -> Cat vftable bark
    
    delete p1;
    delete p2;
    
    return 0;
}
```

**函数体动态绑定，默认参数静态绑定**；`Base* p = new Derive(); p->show();` 调的是 `Derive::show`，但参数 `i` 用的是 `Base` 声明的 `10` —— 输出 `call Derive::show i:10`

```c++
class Base
{
public:
    virtual void show(int i = 10)
    cout << "call Base::show i:" << i << endl;
};

class Derive : public Base
{
public:
void show(int i = 20)
cout << "call Derive::show i:" << i << endl;
};

int main()
{
    Base *p = new Derive();//虚析构函数
    p->show(); // 动态绑定 p-> Derive
    delete p;
    return 0;
}
```

```c++
#include <iostream>
using namespace std;

class Base
{
public:
    // 注意：虚函数使用默认参数，且权限为 public
    virtual void show() 
    {
        cout << "call Base::show i:" << i << endl;
    }
    virtual ~Base() {} 
};

class Derive : public Base
{
private: // 注意：派生类中改成了 private
    // 重写了虚函数
    void show() 
    {
        cout << "call Derive::show i:" << i << endl;
    }
};

int main()
{
    // 1. 基类指针指向派生类对象
    Base *p = new Derive(); 

    /* 
     * 编译阶段（静态绑定）：
     * 编译器看到 p 是 Base* 类型，检查 Base::show 的访问权限。
     * 因为 Base::show 是 public，所以编译通过。
     
     * 运行阶段（动态绑定）：
     * 通过 p 对象的 vfptr 找到 Derive 的虚函数表。
     * 执行 vftable 中的 Derive::show 函数。
     * 如果两个访问权限互换，则不能运行。
     */
    p->show(); 

    delete p;
    return 0;
}
```

```c++
#include <iostream>
#include <cstring>
using namespace std;

class Base
{
public:
    Base()
    {
        cout << "call Base()" << endl;
        clear();
    }
    void clear() { memset(this, 0, sizeof(*this)); } // 核心破坏点
    virtual void show()
    {
        cout << "call Base::show()" << endl;
    }
};

class Derive : public Base
{
public:
    Derive()
    {
        cout << "call Derive()" << endl;
    }
    void show() override
    {
        cout << "call Derive::show()" << endl;
    }
};

int main()
{
    Base *pb1 = new Base();
    pb1->show();   // 崩溃点 1
    /*
    第一层（现象）：因为对象的虚函数表指针 vfptr 被置为了空指针。调用虚函数时，程序试图去空指针指向的				 虚表里找函数地址，从而触发了段错误。
	第二层（原因）：因为在 Base 的构造函数中，调用了 clear() 里的 memset(this, 0, 							 sizeof(*this))，把整个对象的内存清零了。
     */
    delete pb1;

    Base *pb2 = new Derive();
    // 等价于：
    // 1. 申请内存
    // 2. pb2 = 内存地址
    // 3. 调用 Base::Base() -> 这里 vfptr 被设为 Base 的虚表，然后 memset 全部清零
    // 4. 调用 Derive::Derive() -> 这里 vfptr 被重新设为 Derive 的虚表
    pb2->show();
    delete pb2;

    return 0;
}
```

## 23.虚基类 vbptr和vbtable:

cl 源文件名 /d1reportSingleClassLayout类名   		查看类的结构

抽象类(有纯虚函数的类) / 虚基类
		virtual
		1.修饰成员方法是虚函数
		2.可以修饰继承方式，是虚继承。被虚继承的类，称作虚基类

**`vbptr` (Virtual Base Pointer)**：虚基类指针。它是**对象内存中的隐藏成员**，就像 `vfptr` 一样。它指向 		`vbtable`。

**`vbtable` (Virtual Base Table)**：虚基类表。它是**类级别的全局数组**。里面存放着**偏移量**，记录了当前		类对象到虚基类对象子部分的**内存偏移**。



## 24.菱形继承的问题：

![image-20261120200927069](c++笔记.assets/image-20261120200927069.png)



1. **数据冗余**：D的对象里存了**两份**A的成员变量，浪费内存。
2. **二义性（报错）**：代码里写 `d.a = 10;` 编译器会报错，因为它不知道你是给B里的那个a赋值，还是给C里的那个a赋值。

![image-20261120201127024](c++笔记.assets/image-20261120201127024.png)

图中A的成员必须由D来初始化，因为A的成员离D更近，并且为了解决二义性的问题，需要用虚基类来解决，也就是B和C必须去继承A的虚基类。

## 25.C++四种类型强转：

 int a= (int)b;
		const_cast ：去掉（指针或引用）常量属性的一个类型转换
		static_cast：提供编译器认为安全的类型转换（没有任何联系的类型之间的转换就被否定了)
		reinterpret_cast:类似于c风格的强制类型转换 
		dynamic_cast：主要用在继承结构中，可以支持RTTI类型识别的上下转换

```c++
        const int a = 10;
        int *p1 = (int*)&a;
        int *p2 = const_cast<int*>(&a);
        const_cast<这里面必须是指针或者引用类型 int* int&>
        int b = const_cast<int>(a);
```

```c++
#include <iostream>


class Base
{
public:
    virtual void func() = 0;
};

class Derivel : public Base
{
public:
    void func() { std::cout << "call Derivel::func" << std::endl; }
};

class Derive2 : public Base
{
public:
    void func() { std::cout << "call Derive2::func" << std::endl; }
    void derive02func()
    {
        std::cout << "call Derive2::derive02func" << std::endl;
    }
};


void showFunc(Base *p)
{
    // dynamic_cast会检查p指针是否指向的是一个Derive2类型的对象?
    //p->vfptr->vftable RTTI信息 如果是，dynamic_cast转换类型成功，
    // 返回Derive2对象的地址，给pd2;否则返回nul1ptr
    Derive2 *pd2 = dynamic_cast<Derive2*>(p);
    if (pd2 != nullptr)
    {
        pd2->derive02func();
    }
    else
    p->func();//动态绑定 *p的类型 Derive2 derive02func
}

int main()
{
    Derivel d1;
    Derive2 d2;
    showFunc(&d1);
    showFunc(&d2);
    return 0;
}
```



## 26.STL:

### 一.标准容器:

#### 	1.顺序容器:

##### 			1).vector:向量容器

底层数据结构：动态开辟的数组，每次以原来空间大小的2倍进行扩容的

vector<int>vec; 
	增加：
		vec.push_back(20)；末尾添加元素o(1) 导致容器扩容
		vec.insert(it，20)；it迭代器指向的位置添加一个元素20 0(n) 导致容器扩容
	删除：
		vec.pop_back()；末尾删除元素 o(1)
		vec.erase(it)；删除it迭代器指向的元素o(n)
	查询：
		operator[]下标的随机访问vec[5] 0(1)
		iterator迭代器进行遍历
		find, for_each
		for_each =>通过iterator来实现的
		注意：对容器进行连续插入或者删除操作(insert/erase)，一定要更新代器，否则第一次insert或者erase					完成，迭代器就失效了
	常用方法介绍
		size()
		empty()
		reserve(20):vector预留空间的		只给容器底层开辟指定大小内存空间，并不会添加新元素
		resize(20):容器扩容用的				  不只给容器底层开辟指定大小内存空间，而且不会添加新元素
		swap：两个容器进行元素交换

```c++
#include <vector>
#include <iostream>
int main()
{
    std::vector<int> vec;
    for(int i=0;i<10;i++)
    {
        vec.push_back(rand()%100+1);
    }
    for(auto i : vec)
    {
        std::cout<<i<<" ";
    }
    std::cout<<"\n";



#if 0
    //给 vector 容器中所有的奇数前面，都添加一个比它小 1 的偶数
    auto it1 = vec.begin();
    for(auto i : vec)
    {
        std::cout<<i<<" ";
    }
    std::cout<<"\n";
    
    for(;it1 != vec.end() ;++it1)
    {
        if(*it1 % 2 != 0)
        {
            it1 = vec.insert(it1 , *it1 - 1);
            ++it1;
        }
    }
    for(auto i : vec)
    {
        std::cout<<i<<" ";
    }
    std::cout<<"\n";
#endif


#if 0
    //通过迭代器遍历vector容器完成偶数的删除
    auto it2 = vec.begin();
    for( ;it2 != vec.end();)
    {
        if(*it2 % 2 == 0)
        {
            it2 = vec.erase(it2);
        }
        else 
        ++it2;
    }

    for(auto i : vec)
    {
        std::cout<<i<<" ";
    }
    std::cout<<"\n";
#endif    
    return 0;
}
```

##### 2).deque:**双端都可进出的序列容器**

deque是一个二维的

第一维是按照二倍扩容的，然后第二维放在第一维的中间，方便前后都可以插入元素

怎么放呢？oldsize / 2 就是扩容后放的位置

![image-20261122104502713](c++笔记.assets/image-20261122104502713.png)

![image-20261122104540567](c++笔记.assets/image-20261122104540567-17953155451431.png)

**两端插入操作：**

- `push_back(elem);`          //在容器尾部添加一个数据
- `push_front(elem);`        //在容器头部插入一个数据
- `pop_back();`                   //删除容器最后一个数据
- `pop_front();`                 //删除容器第一个数据

指定位置操作：

* `insert(pos,elem);`         //在pos位置插入一个elem元素的拷贝，返回新数据的位置。
* `insert(pos,n,elem);`     //在pos位置插入n个elem数据，无返回值。
* `insert(pos,beg,end);`    //在pos位置插入[beg,end)区间的数据，无返回值。
* `clear();`                           //清空容器的所有数据
* `erase(beg,end);`             //删除[beg,end)区间的数据，返回下一个数据的位置。
* `erase(pos);`                    //删除pos位置的数据，返回下一个数据的位置。

**数据存取：**

* `at(int idx); `     //返回索引idx所指的数据
* `operator[]; `       //返回索引idx所指的数据
* `front(); `            //返回容器中第一个数据元素
* `back();`              //返回容器中最后一个数据元素

##### 3).list：链表容器 

底层数据结构：双向的循环链表 		pre data next
		list<int> mylist;
	增加:
		mylist.push_back(20)； 	从末尾添加元素o(1)
		mylist.push_front(20); 	从首部添加元素 0(1) // vec.insert(vec.begin(), 20) 0(n)
		mylistinsert(it，20)；	it指向的位置添加元素 o(1) // 链表中进行insert的时候，先要进行一个query查													询操作，对于链表来说，查询操作效率就比较慢了
	删除:
		mylistpop_back()； 从末尾删除元素o(1)
		mylistpop_front();从首部删除元素o(1)
		mylist.erase(it)； 从it指向的位置删除元素o(1)
	查询搜索:
		iterator(连续的insert和erase一定要考虑迭代器失效的问题)I

##### 4).三者比较：

vector特点：动态数组，内存是连续的，2倍的方式进行扩容， vector<int> vec; 0-1-2-4-8								...reserve(20)

deque特点：动态开辟的二维数组空间，第二维是固定长度的数组空间，扩容的时候（第一维的数组进行								2倍扩容)
		面经问题：

deque底层内存是否是连续的? 		并不是,每一第二维是连续的，

###### **vector和deque之间的区别?**

1.底层数据结构:
		2.前中后插入删除元素的时间复杂度：末尾 o(1) 		前 deque 0(1) vector (n)
		3.对于内存的使用效率：vector 需要的内存空间必须是连续的 deque 可以分块进行数据存储，不需要内			存空间必续是一块连续的。

4.在中间进行insert或者erase，vector和deque它们的效率谁能好一点(vector)？谁能差一点(deque)?

​	由于deque的第二维内存空间不是连续的，所以在deque中间进行元素的insert或者erase，造成元素			移动的时候比vector要慢,也就是deque需要借用指针进行寻址。

###### vector和list之间的区别：

vector和list之间的区别? 数组:增加删除O(n) 查询O(n) 随机访问O(1) 链表：(考虑搜索的时间)增加删除															O(1)
		1底层数据结构：		数组 		双向循环链表

#### 	2.容器适配器:

##### 	怎么理解这个适配器？

1.适配器底层没有自己的数据结构，它是另一个容器的封装，它的方法全部由底层依赖的容器进行实现

2.没有实现自己的迭代器

```c++
template<typename T, typename Container=deque<T>>

class Stack
{
public:
	void push(const T &val) { con.push back(val); )
	void pop() { con.pop_back();)
	T top()const { return con.back();)
private:
	Container con;
};
int main()
{
    return 0;
}
```

**stack:** 	push入栈	 pop出栈 	top查看栈顶元素 	empty判断栈空 	size返回元素个数

**queue:** 	push入队 pop出队 front查看队头元素 back查看队尾元素 empty判断队空 size返回元素个数

queue => deque 为什么不依赖vector呢?？？
		stack => deque 为什么不依赖vector呢?？?
1.vector的初始内存使用效率太低了! 没有deque好 
2.对于queue来说，需要支持尾部插入，头部删除，0(1) 如果queue依赖vector，其出队效率很低
3.vector需要大片的连续内存，而deque只需要分段的内存，当存储大量数据时，显然deque对于内存的利用率更好一些

**priority_queue:** 	push入队 pop出队 top查看队顶元素 empty判断队空 size返回元素个数默认：大根堆

priority_queue => vector 为什么依赖vcetor?

底层默认把数据组成一个大根堆结构 在一个内存连续的数组上构建一个大根堆或者小根堆的

它是根据根节点 I，判断它下面的各个节点，也就是 2I+1 和 2I+2



#### 	3.关联容器:

1.各个容器底层的数据结构  O(1)  O(log2n)

2.常用增删查方法
			增加:insert(val)
			遍历：iterator自己搜索， 调用find成员方法
			删除:erase(key) erase(it)

##### 		1).无序关联容器:	链式哈希表  增删改O(1)

set:集合 key 

unordered_set 单重集合

unordered_multiset 多重集合

```c++
#include <iostream>
#include <set>
#include <map>
#include <unordered_set>
#include <unordered_map>

int main()
{
    std::unordered_set<int> set1;
    for(int i=0;i<50;i++)
    {
        set1.insert(rand() % 20 + 1);
    }

    std::cout<<set1.size()<<std::endl;
    std::cout<<set1.count(15)<<std::endl;


    auto it1 = set1.begin();
    for (; it1 != set1.end(); ++it1)
    {
        std::cout << *it1 << " ";
    }
    std::cout << std::endl;
    
    set1.erase(20);//按key值删除元素
    for (it1 = set1.begin(); it1 != set1.end(); )
    {
        if (*it1 == 30)
        it1  = set1.erase(it1);// 调用erase,it1迭代器就失效了
        else ++it1;
    }

    //用find函数进行删除
    it1 = set1.find(20);
    if(it1 != set1.end())
    {
        set1.erase(it1);
    }

    for(auto i : set1)
    {
        std::cout<<i<<" ";
    }
    return 0;
}
```

map:映射表[key,value]

unordered_map 单重映射表

unordered_multimap 多重映射表

##### 		2).有序关联容器:	红黑树	增删查O(log2n)

### 二.近容器:



### 三.迭代器:

const_iterator:常量的正向迭代器只能读，而不能写了
		iterator:普通的正向迭代器
		reverse_iterator:普通的反向迭代器
		const_reverse_iterator:常量的反向迭代器

### 四.函数对象(仿函数)：

定义：把有operator()小括号运算符重载函数的对象称作函数对象或者称作仿函数



1.通过函数指针来调用函数是没有办法内联的,效率很低，因为有函数调用开销

```c++
#include <iostream>

template<typename T>
bool my_greater(T a ,T b)
{
    return a > b;
}
template<typename T>
bool my_less(T a , T b)
{
    return a < b;
}

template<typename T , typename Compare>
bool compare(T a , T b , Compare comp)
{
    //通过函数指针来调用函数是没有办法内联的,效率很低，因为有函数调用开销
    return comp(a , b);
}

int main()
{
    std::cout<<compare(10 , 20 ,my_greater<int>)<<std::endl;
    std::cout<<compare(10 , 20 ,my_less<int>)<<std::endl;
    return 0;
}
```

1.通过函数对象调用operator()，可以省略函数的调用开销，比通过函数指针调用函数(不能够in1ine内联调用）效率高
		2.因为函数对象是用类生成的，所以可以添加相关的成员变量，用来记录函数对象使用时更多的信息

```C++
#include <iostream>

template<typename T>
struct my_greater
{
    bool operator()(T a ,T b)
    {
        return a > b;
    }
};

template<typename T>
struct my_less
{
    bool operator()(T a ,T b)
    {
        return a < b;
    }
};

template<typename T, typename Compare>
bool compare(T a, T b, Compare comp)
{
    return comp(a , b);
}

int main()
{
    std::cout<<compare(10 , 20 ,my_greater<int>())<<std::endl;
    std::cout<<compare(10 , 20 ,my_less<int>())<<std::endl;
    return 0;
}
```



### 五.泛型算法:

sort,find,find_if,binary_search,for_each
		特点一：泛型算法的参数接收的都是迭代器
		特点二：泛型算法的参数还可以接收函数对象
	绑定器(适配器) + 二元函数对象---> 	一元函数对象
		bind1st:把二元函数对象的operator()(a，b)的第一个形参绑定起来
		bind2nd:把二元函数对象的operator()(ab)的第二个形参绑定起来



# c++高级笔记

## 一：对象的应用优化、右值引用的优化

### 1.对象的使用在背后调用了哪些方法？

#### 			ex1：

```c++
#include <iostream>
using namespace std;

class Test
{
public:
    Test(int a = 10) : ma(a)
    {
        cout<<"Test()"<<endl;
    }
    Test(const Test &t) : ma(t.ma)
    {
        cout<<"const Test&"<<endl;
    }
    Test& operator=(const Test &t)
    {
        cout<<"operator="<<endl;
        ma = t.ma;
        return *this;
    }
    ~Test()
    {
        cout<<"~Test()"<<endl;
    }
private:
    int ma;
};
int main()
{
    Test t1;
    Test t2(t1);
    Test t3 = t1;
    // Test(20)     显示生成临时对象
    //临时对象用于拷贝构造函数，编译器会自动优化成初始化
    //C++编译器对于对象构造的优化：用临时对象生成新对象的时候，临时对象
    //就不产生了，直接构造新对象就可以了
    Test t4 = Test(20);
    cout<<"---------"<<endl;

    t4 = t2;
    //构造显示临时对象，然后调用运算符重载函数
    //临时对象的析构在语句结束后直接析构
    t4 = Test(30); 
    t4 = (Test)30;      //int->Test

    //隐式生成临时对象
    t4 = 30;
    cout<<"---------"<<endl;

    //语句结束后，p指向的是一个已经析构的临时对象
    Test *p = &Test(40);
    //引用不会，相当于给临时对象起了一个名字
    const Test &ref = Test(50);

    return 0;
}
```

#### 			ex2：

```c++
#include <iostream>
using namespace std;

class Test
{
public:
    Test(int a = 10 , int b = 10) : ma(a) , mb(b)
    {
        cout<<"Test()"<<endl;
    }
    Test(const Test &t) : ma(t.ma) , mb(t.mb)
    {
        cout<<"Test(const Test&)"<<endl;
    }
    Test& operator=(const Test &t)
    {
        cout<<"operator="<<endl;
        ma = t.ma;
        mb = t.mb;
        return *this;
    }
    ~Test()
    {
        cout<<"~Test()"<<endl;
    }
private:
    int ma;
    int mb;
};
Test t1(10 , 10);       //1.Test()
int main()
{
    Test t2(20, 20);    //3.Test()
    Test t3 = t2;       //4.Test(const Test&)
    //静态变量在程序运行的时候，内存已经存在于数据段了
    //但是初始化是在运行到它的时候
    static Test t4 = Test(30, 30);      //5.Test()
    t2 = Test(40, 40);      //6.Test()  operator=  ~Test()
    t2 = (Test) (50, 50); //逗号表达式，7.Test()  operator= ~Test()
    t2 = 60;        //隐式对象  8.Test()  operator= ~Test()
    Test *p1 = new Test(70, 70);    //9.Text()
    Test *p2 = new Test[2];     //10.Text() Test()
    //Test *p3 = &Test(80, 80);   //11.Test() ~Test()  XXX会有错
    const Test &p4 = Test(90, 90);  //12.Test()
    delete p1;      //13.~Test()
    delete[]p2;     //14.~Test() ~Test()

    return 0;
}
Test t5(100 , 100);     //2.Test()
```

### 2.函数对象在调用过程中，对象用了哪些方法？

```c++
#include <iostream>
using namespace std;

class Test
{
public:
    Test(int a = 10) : ma(a)
    {
        cout<<"Test()"<<endl;
    }
    Test(const Test &t) : ma(t.ma)
    {
        cout<<"const Test&"<<endl;
    }
    Test& operator=(const Test &t)
    {
        cout<<"operator="<<endl;
        ma = t.ma;
        return *this;
    }
    ~Test()
    {
        cout<<"~Test()"<<endl;
    }
    int getData() const 
    {
        return ma;
    }
private:
    int ma;
};

//不能返回局部变量的引用或指针
Test GetObject(Test t)   
{
    int val = t.getData();
    Test tem(val);
    return tem;
}

int main()
{
    Test t1;
    Test t2;
    t2 = GetObject(t1);
    return 0;
}
```

![image-20261124174258278](c++笔记.assets/image-20261124174258278-17955133799171.png)



### 3.总结三条对象优化的原则：

1.函数参数传递过程中，对象优先按引用传递，不要按值传递
		2.函数返回对象的时候，应该优先返回一个临时对象，而不要返回一个定义过的对象
		3.接收返回值是对象的函数调用的时候，优先按初始化的方式接收，不要按赋值的方式接收

![image-20261124195222723](c++笔记.assets/image-20261124195222723.png)

### 4.添加右值引用的拷贝构造函数和赋值重载函数

**移动构造 & 移动赋值（右值引用）的优势：**

1. **避免深拷贝**：直接转移资源（指针）的所有权，而不是复制资源数据。
2. **性能极高**：时间复杂度从拷贝的 `O(N)` 降低到了指针赋值的 `O(1)`。
3. **安全处理悬空指针**：转移资源后，务必将原临时对象的指针置为 `nullptr`，防止原对象析构时重复释放内存（Double Free）。
4. **配合编译器优化**：虽然有时编译器（RVO/NRVO）会直接省略临时对象的创建，但在无法优化（或未开启优化）的复杂场景下，移动语义是保证性能的底线。

```c++
#include <iostream>
using namespace std;
#include <cstring>

class CMyString
{
public:
    CMyString(const char *str = nullptr)
    {
        cout << "CMyString(const char*)" << endl;
        if(str != nullptr)
        {
            mstr = new char[strlen(str) + 1];
            strcpy(mstr , str);
        }
        else
        {
            mstr = new char[1];
            *mstr = '\0';
        }
    }
    ~CMyString()
    {
        cout << "~CMyString()" << endl;
        delete []mstr;
        mstr = nullptr;

    }
    CMyString(const CMyString &p)
    {
        cout << "CMyString(const CMyString&)" << endl;
        mstr = new char[strlen(p.mstr) + 1];
        strcpy(mstr , p.mstr);
    }
    CMyString(CMyString &&p)
    {
        cout << "CMyString(const CMyString&&)" << endl;
        mstr = p.mstr;
        p.mstr = nullptr;
    }
    CMyString &operator=(const CMyString &p)
    {
        if(this == &p)
        {
            return *this;
        }
        cout<<"&operator=(CMyString &)"<<endl;
        delete []mstr;
        mstr = new char[strlen(p.mstr) + 1];
        strcpy(mstr , p.mstr);
        return *this;
    }
    CMyString &operator=(CMyString &&p)
    {
        if(this == &p)
        {
            return *this;
        }
        cout<<"&operator=(CMyString &&)"<<endl;
        delete []mstr;
        mstr = p.mstr;
        p.mstr = nullptr;
        return *this;
    }
    const char *c_str() const 
    {
        return mstr;
    }
private:
    char *mstr;
};

CMyString GetString(CMyString &str)
{
    const char* pstr = str.c_str();
    CMyString tmpStr(pstr);
    return tmpStr;
}

int main()
{
    CMyString str1("aaaaaaaaaaaaaaaaaaaa");
    CMyString str2;
    str2 = GetString(str1);
    cout << str2.c_str() << endl;
    
    CMyString str1 = "aaa";
    vector<CMyString> v1;
    v1.reserve(10);
    v1.push_back(str1);		//调用左值引用拷贝构造函数
    v1.push_back(CMyString("bbb"));	//调用右值引用拷贝构造函数
    return 0;
}
```



### 5.move移动语义和forward类型完美转发

 move(左值)：移动语义 ，得到右值类型
		 forward:类型完美转发，能够识别左值和右值类型



## 二:智能指针

#### 	1.自己实现智能指针:

```c++
#include <iostream>
using namespace std;

template <class T>
class CSmartptr
{
public:
    CSmartptr(T *ptr = nullptr) : mptr(ptr)
    {

    }
    T& operator*()
    {
        return *mptr;
    }
    T* operator->()
    {
        return mptr;
    }
    ~CSmartptr()
    {
        delete mptr;
    }

private:
    T *mptr;
};
int main()
{

    CSmartptr<int> ptr(new int);

    *ptr = 20;

    struct Test
    {
        void test()
        {
            cout<<"create test"<<endl;
        }
    };
    CSmartptr<Test> ptr1(new Test());
    ptr1->test();
    return 0;
}
```

#### 2.不带引用计数的智能指针：

auto_ptr:C++库里面		（不推荐）
		C++11新标准:
		scoped_ptr:没有提供右值拷贝构造函数和赋值重载函数
		unique_ptr:提供了右值拷贝构造函数和赋值重载函数

#### 3.带引用计数的智能指针

shared_ptr和weak _ptr
		带引用计数：多个智能指针可以管理同一个资源 
		带引用计数：给每一个对象资源，匹配一个引用计数;

智能指针  =》  资源的时候》计数+1
		智能指针  =》  不使用资源的时候   =》  引用计数-1   =》  !=0的时候   资源释放了

```c++
#include <iostream>
#include <memory>
using namespace std;


template<class T>
class CntPtr
{
public:
    CntPtr(T *ptr = nullptr)
            : mptr(ptr)
        {
            if(mptr != nullptr)
            {
                mcount = 1;
            }
        }
    void addCnt()
    {
        mcount++;
    }
    int delCnt()
    {
        return --mcount;
    }
private:
    T *mptr;
    int mcount;
};

template <class T>
class CSmartptr
{
public:
    CSmartptr(T *ptr = nullptr) : mptr(ptr)
    {
        mcntptr = new CntPtr<T>(mptr);
    }
    T& operator*()
    {
        return *mptr;
    }
    T* operator->()
    {
        return mptr;
    }

    CSmartptr(const CSmartptr &p)
                : mptr(p.mptr)
                , mcntptr(p.mcntptr)
    {
        if(mptr != nullptr)
        {
            mcntptr->addCnt();
        }
    }
    CSmartptr& operator=(const CSmartptr &p)
    {
        if(this == &p)
        {
            return *this;
        }
        if(0 == mcntptr->delCnt())
        {
            delete mptr;
        }
        mptr = p.mptr;
        mcntptr = p.mcntptr;
        mcntptr->addCnt();
        return *this;
    }
    ~CSmartptr()
    {
        if(0 == mcntptr->delCnt())
        {
            delete mptr;
            mptr = nullptr;
        }
    }

private:
    T *mptr;
    CntPtr<T> *mcntptr;
};


int main()
{
    CSmartptr<int> p1(new int);
    CSmartptr<int> p2(p1);
    CSmartptr<int> p3;
    p3 = p2;
    *p1 = 20;
    cout<<*p2<<" "<<*p3<<endl;
    return 0;
}
```

##### shared_ptr:

 强智能指针,可以改变资源的引用计数

##### weak_ptr:

弱智能指针,不会改变资源的引用计数

weak_ptr  =>  shared_ptr  =>  资源（内存）

##### 问题：

**强智能指针循环引用（交叉引用）是什么问题？什么结果？怎么解决?**

造成new出来的资源无法释放，造成资源泄漏问题 

定义对象的时候使用强智能指针，引用对象的时候使用弱智能指针

**弱智能指针只是一个观察者，不能去改变资源，也不能去调用资源，也不能访问资源**

**但可以提升为强智能指针**

```c++
	shared ptr<A> ps  = _ptra.lock();// 提升方法
```



```c++
#include <iostream>
using namespace std;
#include <memory>

class B;
class A
{
public:
    A()
    {
        cout<<"A()"<<endl;
    }
    ~A()
    {
        cout<<"~A()"<<endl;
    }
    shared_ptr<B> _ptrb;
};

class B
{
public:
    B()
    {
        cout<<"B()"<<endl;
    }
    ~B()
    {
        cout<<"~B()"<<endl;
    }
    shared_ptr<A> _ptra;
};
int main()
{
    shared_ptr<A> pa(new A());
    shared_ptr<B> pb(new B());

    pa->_ptrb = pb;
    pb->_ptra = pa;
    
    //二者引用都为2，不能释放
    cout<<pa.use_count()<<endl;
    cout<<pb.use_count()<<endl;
    
    return 0;
}
```

```c++
class B;
class A
{
public:
    A()
    {
        cout<<"A()"<<endl;
    }
    ~A()
    {
        cout<<"~A()"<<endl;
    }
    weak_ptr<B> _ptrb;
};

class B
{
public:
    B()
    {
        cout<<"B()"<<endl;
    }
    ~B()
    {
        cout<<"~B()"<<endl;
    }
    weak_ptr<A> _ptra;
};
```

#### 4.多线程访问共享对象的线程安全问题：

```c++
#include <iostream>
using namespace std;
#include <memory>
#include <thread>

class B;
class A
{
public:
    A()
    {
        cout<<"A()"<<endl;
    }
    ~A()
    {
        cout<<"~A()"<<endl;
    }
    void test() { cout<<"非常好用的方法\n"<<endl; }
    weak_ptr<B> _ptrb;
};

void handler01(weak_ptr<A> qw)
{
    //Q，访问 A 对象的时候，必须要判断一下这个指针是否存活
    shared_ptr<A> qs = qw.lock();
    if(qs != nullptr)
    {
        qs->test();
    }
    else
    {
        cout<<"A已经析构"<<endl;
    }
}

int main()
{
    {
        shared_ptr<A> p(new A());
        thread t1(handler01 , weak_ptr<A>(p));
        t1.detach();
        std::this_thread::sleep_for(std::chrono::seconds(2));
    }

    std::this_thread::sleep_for(std::chrono::seconds(10));
    //t1.join();
    return 0;
}
```

#### 5.智能指针的删除器：

智能指针的删除器是用来保证智能指针能正确删除资源，就像有些指针指向的是一个数组，有些指针指向的是单个数据，而有些指针指向的是一个文件，它们的 delete 方式都是不同的

不太好，太冗余了

```c++
#include <iostream>
#include <memory>
using namespace std;

template<class T>
class MyDelete 
{
public:
    void operator()(T *ptr) const
    {
        cout<<1<<endl;
        delete []ptr;
    }
};

template<class T>
class MyDeleteFile 
{
public:
    void operator()(T *ptr) const
    {
        cout<<2<<endl;
        fclose(ptr);
    }
};

int main()
{
    unique_ptr<int , MyDelete<int>> ptr1(new int[100]);
    unique_ptr<FILE , MyDeleteFile<FILE>> ptr2(fopen("data.txt" , "w"));
    return 0;
}
```

lambda表达式:

```c++
#include <iostream>
#include <memory>
#include <functional>
using namespace std;

int main()
{
    unique_ptr<int , function<void(int*)>> ptr1(new int[100]
    , [](int *p)->void{
        cout<<1<<endl;
        delete[]p;
        }
    );

    unique_ptr<FILE , function<void(FILE*)>> ptr2(fopen("data.txt" , "w")
    , [](FILE *p)->void{
        cout<<2<<endl;
        fclose(p);
        }
    );
    return 0;
}
```

#### 6.用make_shared替换shared_ptr：

![image-20261205164054852](c++笔记.assets/image-20261205164054852-17964600564512.png)

![image-20261205164402265](c++笔记.assets/image-20261205164402265-17964602435423.png)

优点：

1.内存的分配效率变高了，因为它把 new 出来的资源和强弱指针的引用计数合并到一起了

2.防止资源泄露的风险：
		因为在原本的 shared_ptr 中，new 出来的资源和强弱指针引用计数是分开创建的，有可能会出现一方成		功一方失败，从而导致资源泄露。而 make_shared 是两者同时创建的，则不会导致资源泄露。

缺点：

1.make_shared 无法自定义删除器，也就是说，如果该指针指向的是一个文件资源，则无法释放

2.会导致资源的延迟释放   因为 new 出来的资源和强弱指针的引用计数是在一块内存中，会导致当强指针的引用计数从 1 减为 0 时，会把二者的内存全部释放，但此时 weak（即弱指针）的引用计数尚未减为 0，会导致内存无法归还操作系统，也就是说内存会被延迟释放

## 三:绑定器和函数对象、lambda表达式

#### 1.绑定器的作用：

bind1st：operator()的第一个形参变量绑定成一个确定的值
		bind2nd：operator()的第二个形参变量绑定成一个确定的值

绑定器加上二元函数对象可以转化为一元函数对象

```c++
#include <iostream>
#include <memory>
#include <vector>
#include <algorithm>
#include <ctime>
#include <functional>
using namespace std;

int main()
{

    vector<int> v;
    srand(time(NULL));
    for(int i=0;i<20;i++)
    {
        v.push_back(rand() % 100 + 1);
    }

    for(auto i : v)
    {
        cout<<i <<" ";
    }
    cout<<endl;
    sort(v.begin() , v.end());

    for(auto i : v)
    {
        cout<<i <<" ";
    }
    cout<<endl;

    //二元函数对象
    sort(v.begin() , v.end() , greater<int>());

    for(auto i : v)
    {
        cout<<i <<" ";
    }
    cout<<endl;

    //如果我想要找第一个小于70的数
    auto it = find_if(v.begin() , v.end() , bind1st(greater<int>() , 70));
    if(it != v.end())
    {
        cout<<*it<<endl;
    }
    return 0;
}
```

#### 2.bind绑定器和find_if内部实现:

```c++
#include <iostream>
#include <vector>
#include <algorithm> // 包含 find_if

using namespace std;

// ==========================================
// 第一层：底层真正干活的“绑定器类”模板
// 它负责存储绑定的值和比较器，并重载 () 运算符
// ==========================================
template <typename Compare, typename T>
class MyBinder1st {
private:
    Compare op; // 存比较器（例如 less<int>）
    T value;    // 存绑定的固定值（例如 10）

public:
    // 构造函数：把传进来的实参存到成员变量里
    MyBinder1st(Compare comp, T val) : op(comp), value(val) {}

    // ⭐️ 这就是你问的那个括号重载运算符！
    // 它的返回值才是 bool。当 find_if 传入元素时调用。
    bool operator()(const T& arg) const {
        // 这里的 op 就是 less，等价于执行 less()(value, arg)
        // 即判断 10 < 当前元素 是否成立
        return op(value, arg); 
    }
};

// ==========================================
// 第二层：你截图里的那个函数模板（工厂函数）
// 它的作用是帮你省去手动写模板参数 `<Compare, T>` 的麻烦
// ==========================================
template <typename Compare, typename T>
MyBinder1st<Compare, T> mybind1st(Compare comp, const T& val) {
    // 注意：这里 return 的是一个【对象】，不是 bool！
    // 它利用类型推导，打包生成了一个 MyBinder1st 对象
    return MyBinder1st<Compare, T>(comp, val);
}

int main() {
    vector<int> v = {5, 15, 20, 8, 30};

    // 1. 调用工厂函数 mybind1st
    // 此时 comp 推导为 less<int>，val 推导为 int (10)
    // mybind1st 返回了一个装好 10 和 less 的 MyBinder1st 对象
    auto binder_obj = mybind1st(less<int>(), 10);

    // 2. 把这个对象交给 find_if
    // find_if 内部会遍历 v，把每个元素传给 binder_obj()
    auto it = find_if(v.begin(), v.end(), binder_obj);

    // 3. 检查结果
    if (it != v.end()) {
        cout << "找到了第一个大于 10 的元素: " << *it << endl; 
        // 应该输出 15
    } else {
        cout << "没找到" << endl;
    }

    return 0;
}
```

#### 3.function的应用：

Function 这个类型就是可以把见过的函数类型保存起来

它与那个函数指针的区别就是，它不只局限于普通的函数，还有一些类的函数

1. **普通全局函数**
2. **类的非静态成员函数**
3. **类的静态成员函数**
4. **函数对象（仿函数）**：就是重载了 `operator()` 的类的实例。
5. **Lambda 表达式**（现代 C++ 最常用的）。

```c++
#include <iostream>
#include <memory>
#include <vector>
#include <algorithm>
#include <ctime>
#include <functional>
#include <string>
using namespace std;

void hello1()
{
    cout<<"hello c++"<<endl;
}

void hello2(string str)
{
    cout<<str<<endl;
}

class Test
{
public:
    void hello(string str)
    {
        cout<<str<<endl;
    }
};

int main()
{

    function<void()> fun1 = hello1;
    fun1();

    function<void(string)> fun2 = hello2;
    fun2("hello java");

    function<int(int , int)> fun3 = [](int a ,int b)->int{
        return a+b;
    }; 
    cout<<fun3(10 , 20)<<endl;

    Test t;
    function<void(Test* , string)> fun4 = &Test::hello;
    fun4(&t , "hello");
    
    return 0;
}
```



#### 4.模板的完全特例化和部分特例化:

```C++
#include <iostream>
#include <memory>
#include <vector>
#include <algorithm>
#include <ctime>
#include <functional>
#include <string>
using namespace std;


template<class T>
class Vector
{
public:
    Vector()
    {
        cout<<"call Vector template init"<<endl;
    }
};

//模板完全特例化
template<>
class Vector<char *>
{
public:
    Vector()
    {
        cout<<"call Vector(char *) init"<<endl;
    }
};

//模版部分特例化
template<class Ty>
class Vector<Ty *>
{
public:
    Vector()
    {
        cout<<"call Vector<Ty *> init"<<endl;
    }
};

int sum(int a , int b)
{
    return a + b;
}
int main()
{
    int(* func)(int , int) = sum;
    cout<<func(10 , 20);

    typedef int FUNC1 (int , int);
    FUNC1 *func1 = sum;
    cout<<(*func1)(30 , 20)<<endl;
    return 0;
}
```

#### 5.function的实现：

```c++
#include <iostream>
#include <memory>
#include <vector>
#include <algorithm>
#include <ctime>
#include <typeinfo.h>
#include <functional>
#include <string>
using namespace std;

void hello(string str)
{
    cout<<str<<endl;
}
int sum(int a , int b)
{
    return a+b;
}

template<class T>
class MyFunction
{

};

template<class R , class... A>
class MyFunction<R(A...)>
{
public:
    using PFUNC = R(*)(A...);
    MyFunction(PFUNC pfunc) : _pfunc(pfunc)
    {

    }
    R operator()(A... arg)
    {
        return _pfunc(arg...);
    }
private:
    PFUNC _pfunc;
};

int main()
{
    MyFunction<void(string)> fun1(hello);
    fun1("hello world");
    MyFunction<int(int , int)> fun2(sum);
    cout<<fun2(10 , 20)<<endl;
    return 0;
}
```

#### 6.function和bind的应用：

```c++
#include <iostream>
#include <memory>
#include <vector>
#include <algorithm>
#include <functional>
#include <string>
#include <thread>
using namespace std;

class Thread
{
public:
    Thread(function<void()> func) : _func(func)
    {

    }
    thread start()
    {
        thread t(_func);
        return t;
    }
private:
    function<void()> _func;
};

class ThreadPool
{
public:
    ThreadPool()
    {

    }
    ~ThreadPool()
    {
        for(int i=0;i<_pool.size();i++)
        {
            delete _pool[i];
        }
    }

    void startpool(int size)
    {

        for(int i=0;i<size;i++)
        {
            _pool.push_back(new Thread(bind(&ThreadPool::runInThread
                    , this , i)));
        }

        for(int i=0;i<size;i++)
        {
            _handler.push_back(_pool[i]->start());
        }

        for(thread &t : _handler)
        {
            t.join();
        }
    }
private:
    vector<Thread*> _pool;
    vector<thread> _handler;
    //把成员函数当做线程函数
    void runInThread(int id)
    {
        cout<<"runInThread id:"<<id<<endl; 
    }
};

int main()
{
    ThreadPool pool;
    pool.startpool(10);
    return 0;
}
```

#### 7.lambda表达式：

函数对象的缺点：

使用泛型算法的时候，参数的传递

比较性质或者那些自定义操作

像优先队列需要传一些大根堆、小根堆

这样会造成资源的浪费

lambda表达式的语法:
		\[捕获外部变量](形参列表)->返回值(操作代码)；
		如果lambda表达式的返回值不需要， 那么退回值"可以省略的

\[捕获外部变量]

[] : 表示不捕获任何外部变量

[=] : 以传值的方式捕获外部所有变量

[&]：以传引用的方式捕获外部的所有变量
		[this]：捕获外部的this指针
		[=，&a]：以传值的方式捕获外部的所有变量，但是a变量以传引用的方式捕获
		[a，b]：以值传递的方式捕获外部变量a和b
		[a, &b]：a以值传递捕获，b以传引用的方式捕获

```c++
#include <iostream>
#include <memory>
#include <vector>
#include <algorithm>
#include <ctime>
#include <typeinfo.h>
#include <functional>
#include <string>
using namespace std;
int main()
{
    auto func1 = []()->void{
        cout<<"hello world"<<endl;
    };
    func1();

    auto func2 = [](int a , int b)->int{
        return a+b;
    };
    cout<<func2(10 , 20)<<endl;

    vector<int> v1;
    for(int i=0;i<20;i++)
    {
        v1.push_back(rand() % 100 + 1);
    }
    for(int i : v1)
    {
        cout<<i<<" ";
    }

    cout<<endl;
    auto it = find_if(v1.begin() , v1.end() , [](int a)->bool{
        return a < 65;
    });
    if(it != v1.end())
    {
        v1.insert(it , 65);
    }

    for_each(v1.begin() , v1.end() , [](int a){
        cout<<a<<" ";
    });

    return 0;
} 
```

```c++
int main()
{
    map<int , function<int(int , int)>> calculateMap;
    calculateMap[1] = [](int a , int b)->int{
        return a + b;
    };
    calculateMap[2] = [](int a , int b)->int{
        return a - b;
    };
    calculateMap[3] = [](int a , int b)->int{
        return a * b;
    };
    calculateMap[4] = [](int a , int b)->int{
        return a / b;
    };

    int ret;
    while(cin>>ret)
    {
        cout<<"10+20 = "<<calculateMap[ret](10 , 20)<<endl;
    }
    return 0;
} 
```

```c++
#include <iostream>
#include <memory>
#include <vector>
#include <algorithm>
#include <ctime>
#include <typeinfo.h>
#include <functional>
#include <string>
#include <map>
#include <queue>
using namespace std;

class Data
{
public:
    Data(int ma , int mb) : _ma(ma) , _mb(mb)
    {

    }
    int _ma;
    int _mb;
};
int main()
{
    using FUNC = function<bool(Data &, Data &)>;
    priority_queue<Data , vector<Data> , FUNC> 
    pq([](Data &p1 , Data &p2)->bool
    {
        return p1._ma > p2._ma;
    });


    pq.push(Data(10,20));
    pq.push(Data(20,20));
    pq.push(Data(20,10));

    while(!pq.empty())
    {
        cout<<pq.top()._ma<<" "<<pq.top()._mb<<endl;;
        pq.pop();
    }
    return 0;
} 
```



## 四:C++11内容汇总、多线程应用实践

### 一.c++标准相关的内容 总结一下

#### 1.关键字和语法：

auto:可以根据右值推导出来左值类型，左边变量的类型也就已知了，方便简化代码

nullptr:给指针专门用的，能够与整数进行区别

foreach:可以遍历容器,数组等

for(auto i : container)			==>底层就是用指针或者迭代器来实现的

{

}

右值引用：move移动语义函数和forward类型完美转发函数

模版新特性：typename... A 表示可变参

#### 2.绑定器和函数对象

function:函数对象

bind:绑定器

lambda表达式

#### 3.智能指针：

shared_ptr 和 weak_ptr

#### 4.容器：

set和map 红黑树 O（logn）

unordered_set和unordered_map 哈希表		O（1）

#### 5.emplace容器剖析：

```c++
#include <iostream>
#include <thread>
#include <queue>
#include <mutex>
#include <memory>
#include <list>
#include <unordered_map>
#include <string>
using namespace std;


class Test
{
public:
    Test(int a)
    {
        cout<<"Test(int)"<<endl;
    }
    Test(int a , int b) 
    {
        cout<<"Test(int,int)"<<endl;
    }
    Test(const Test&) 
    {
        cout<<"Test(const int &)"<<endl;
    }
    Test(Test &&)
    {
        cout<<"Test(Test &&)"<<endl;
    }
    ~Test()
    {
        cout<<"~Test()"<<endl;
    }
};

int main()
{
    Test t1(10);
    vector<Test> v;
    v.reserve(100);

    cout<<"============"<<endl;
    //直接插入已构造好的对象   无区别
    v.push_back(t1);
    v.emplace_back(t1);
    cout<<"============"<<endl;
    
    //直接插入临时对象  无区别
    v.push_back(Test(20));
    v.emplace_back(Test(20));
    cout<<"============"<<endl;

    //给emplace 传入 test 对象构造所需要的参数，直接在容器底层构造对象即可
    v.emplace_back(20);
    v.emplace_back(20,20);
    cout<<"============"<<endl;

    return 0;
}
```

```c++
#include <iostream>
#include <thread>
#include <queue>
#include <mutex>
#include <memory>
#include <list>
#include <unordered_map>
#include <string>
using namespace std;

class Test
{
public:
    Test(int a)
    {
        cout<<"Test(int)"<<endl;
    }
    Test(int a , int b) 
    {
        cout<<"Test(int,int)"<<endl;
    }
    Test(const Test&) 
    {
        cout<<"Test(const int &)"<<endl;
    }
    Test(Test &&)
    {
        cout<<"Test(Test &&)"<<endl;
    }
    ~Test()
    {
        cout<<"~Test()"<<endl;
    }
};

//实现一下容器的空间配置器
template<class T>
struct MyAllocate
{
    T *allocate(size_t size)
    {
        return (T*)malloc(size * sizeof(T));
    }
    void deallocate(T *ptr)
    {
        free(ptr);
    }
    template<class... Type>
    void construct(T *ptr , Type&&... args)
    {
        new (ptr) T(std::forward<Type>(args)...);
    }
    void destory(T *ptr)
    {
        ptr->~T();
    }

};

template<class T , class Alloc = MyAllocate<T>>
class Vector
{
public:
    Vector() : _vec(nullptr) , _size(0) , _index(0) {}
    //预留空间 ， 使用空间配置器
    void reserve(size_t size)
    {
        _vec = _allocate.allocate(size);
        _size = size;
    } 
    //push_back
    template<class Type>
    void push_back(Type&& val)
    {
        _allocate.construct(_vec + _index , std::forward<Type>(val));
        _index++;
    }

    //!!! 引用折叠，然后可变参   arg 既可以是左值也可以是右值
    //当arg的类型是type&的时候，左值引用加右值引用折叠成左值引用
    //当arg类型是type / type&& 时，右值+右值=右值
    template<class... Type>
    void emplace_back(Type&&... args)
    {
        //不管是左值引用还是右值引用变量，它本身都是一个左值。
        //在传递的过程中，你必须保证它的原始状态是不变的，
        //也就是说需要用到类型完美转发 forward
        _allocate.construct(_vec + _index , std::forward<Type>(args)...);
        _index++;
    }
    ~Vector()
    {
        for(int i = 0 ; i < _index ; i++)
        {
            _allocate.destory(_vec + i);
        }

        if(_vec) _allocate.deallocate(_vec);
        _vec = nullptr;
    }
private:
    T* _vec;
    int _size;
    int _index;
    Alloc _allocate;
};

int main()
{
    Test t1(10);
    vector<Test> v;
    v.reserve(100);

    cout<<"============"<<endl;
    //直接插入已构造好的对象   无区别
    v.push_back(t1);
    v.emplace_back(t1);
    cout<<"============"<<endl;
    
    //直接插入临时对象  无区别
    v.push_back(Test(20));
    v.emplace_back(Test(20));
    cout<<"============"<<endl;

    //给emplace 传入 test 对象构造所需要的参数，直接在容器底层构造对象即可
    v.emplace_back(20);
    v.emplace_back(20,20);
    cout<<"============"<<endl;

    return 0;
}
```



### 二.c++语言级别的多线程编程：

#### 1.thread基本：

1.怎么创建启动一个线程?
			std::thread定义一个线程对象，传入线程所需要的线程函数和参数，线程自动开启
		2.子线程如何结束?
			子线程函数运行完成，线程就结束了
		3.主线程如何处理子线程?
			join
			detach

#### 2.thread模拟车站三个买票窗口：

```c++
#include <iostream>
#include <thread>
#include <list>
#include <mutex>
using namespace std;

int ticketcount = 50;
std::mutex m;

void sellTicket(int index)
{
    while(1)
    {
        {
            //虽然这个锁是智能解锁，但是它还必须规范它的作用域
            //所以我们运用了更方便的unique_mutex
            //std::lock_guard<std::mutex> lock(m);
            //这个锁的好处就是可以自己手动地上锁和解锁
            std::unique_lock<std::mutex> lock(m);
            //m.lock();
            if(ticketcount > 0)
            {
                cout<<"窗口"<<index<<"卖出了第"<<ticketcount<<"张票"<<endl;
                ticketcount--;
                //m.unlock();
            }
            else
            {
                //m.unlock();
                break;
            }
            lock.unlock();
        }
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
    }

    return;
}

int main()
{
    std::list<std::thread> tlist;
    for(int i = 1;i <= 3;i++)
    {
        tlist.push_back(std::thread(sellTicket , i));
    }

    for(auto &i : tlist)
    {
        i.join();
    }
    cout<<"买票结束"<<endl;
    return 0;
}
```

#### 3.c++线程间的同步通信机制：

多线程编程两个问题：
		1.线程间的互斥
			竟态条件  =》 临界区代码段   =》 保证原子操作  =》互斥锁mutex     轻量级的无锁实现CAS
			strace ./a.out mutex => pthread mutex_t
		2.线程间的同步通信

Thread 这个线程是不可拷贝的，它里面的拷贝构造函数和复制重载函数 delete 掉了

生产者消费者线程模型

```c++
#include <iostream>
#include <thread>
#include <queue>
#include <mutex>
#include <condition_variable>
using namespace std;

std::mutex m;       //定义互斥锁
std::condition_variable cv;     //定义条件变量

class Queue
{
public:
    void put(int val)
    {
        {
            //std::lock_guard<std::mutex> guard(m);
            unique_lock<std::mutex> lock(m);
            while(!q.empty())
            {
                cv.wait(lock);
            }
            q.push(val);
        }
        cv.notify_all();        //通知其他线程
        cout<<"生产者生产了"<<val<<endl;
    }
    int get()
    {
        int i;
        {
            //std::lock_guard<std::mutex> guard(m);
            unique_lock<std::mutex> lock(m);
            while(q.empty())
            {
                cv.wait(lock);
            }
            i = q.front();
            q.pop();
        }
        cv.notify_all();        //通知生产者生产
        cout<<"消费者消费了"<<i<<endl;
        return i;
    }
private:
    queue<int> q;
};

void producer(Queue *q)
{
    for(int i = 1 ; i <= 10 ;i++)
    {
        q->put(i);
        std::this_thread::sleep_for(std::chrono::microseconds(100));
    }
}

void consumer(Queue *q)
{
    for(int i = 1 ; i <= 10 ;i++)
    {
        q->get();
        std::this_thread::sleep_for(std::chrono::microseconds(100));
    }
}

int main()
{
    Queue que;      //两个线程共享的队列
    std::thread t1(producer , &que);
    std::thread t2(consumer , &que);

    t1.join();
    t2.join();
    return 0;
}
```

#### 4.unique_lock 和 lock_guard 区别：

unique_lock:不仅可以用于简单的临界区代码段的互斥操作中，还能用在函数调用

lock_guard：不可能用在函数参数传递或返回的过程中，只能用在简单的临界区代码段的互斥操作中

#### 5.基于CAS操作的atomic原子类型：

#include <atomic>

```c++
#include <iostream>
#include <thread>
#include <queue>
#include <mutex>
#include <condition_variable>
#include <list>
#include <atomic>
using namespace std;

//不使用缓存
volatile std::atomic_bool isReady = false;
volatile std::atomic_int _count  = 0;

void test()
{
    while(!isReady)
    {
        std::this_thread::yield();      //让出时间片
    }

    for(int i=0;i<100;i++)
    {
        _count++;
    }
}
int main()
{
    list<std::thread> l;
    for(int i=0;i<10;i++)
    {
        l.push_back(std::thread(test));
    }

    std::this_thread::sleep_for(std::chrono::seconds(3));
    isReady = true;

    for(auto &t : l)
    {
        t.join();
    }
    cout<<"_count:"<<_count<<endl;
    return 0;
}
```



## 五:设计模式

### 创建型模式

如何**创建对象**，把对象的实例化过程与使用解耦

#### 1.单例模式：

**饿汉式**：还没有获取到实例对象，实例对象就已经产生了	（线程安全的）

**懒汉式**：唯一的实例对象直到第一次获取它的时候才产生

##### 不安全的懒汉式和安全饿汉式：

```c++
#include <iostream>
#include <thread>
#include <queue>
#include <list>
using namespace std;

//懒汉式单例模式
//这个单例模式不是线程安全的
//因为在获取唯一实例对象的接口方法中，当一个线程进入了 if 函数里面
//然后当前线程的CPU时间片到时，切换到下一个线程
//下一个线程同样也进入了if里面
class Singleton
{
public:
    static Singleton* getInstance()     //3.获取类的唯一实例对象的接口方法
    {
        if(instance == nullptr)
        {
            instance = new Singleton();
        }

        return instance;
    }
private:
    static Singleton *instance;      //2.定义一个唯一的类的实例对象指针
    Singleton()     //1.构造函数私有化
    {

    }
    Singleton(const Singleton &) = delete;
    Singleton &operator=(const Singleton &) = delete;

};

Singleton *Singleton::instance = nullptr;

int main()
{
    Singleton *p1 = Singleton::getInstance();
    Singleton *p2 = Singleton::getInstance();
    Singleton *p3 = Singleton::getInstance();


    return 0;
}

//饿汉式单例模式
/*
class Singleton
{
public:
    static Singleton* getInstance()     //3.获取类的唯一实例对象的接口方法
    {
        return &instance;
    }
private:
    static Singleton instance;      //2.定义一个唯一的类的实例对象
    Singleton()     //1.构造函数私有化
    {

    }
    Singleton(const Singleton &) = delete;
    Singleton &operator=(const Singleton &) = delete;

};

Singleton Singleton::instance;

int main()
{
    Singleton *p1 = Singleton::getInstance();
    Singleton *p2 = Singleton::getInstance();
    Singleton *p3 = Singleton::getInstance();


    return 0;
}
*/

```

##### 线程安全的懒汉式单例模式：

```
std::mutex m;

class Singleton
{
public:
    static Singleton* getInstance()     //3.获取类的唯一实例对象的接口方法
    {
        if(instance == nullptr)
        {
            lock_guard<std::mutex> lock(m);
            if(instance == nullptr)
                instance = new Singleton();
        }

        return instance;
    }
private:
    static Singleton *instance;      //2.定义一个唯一的类的实例对象指针
    Singleton()     //1.构造函数私有化
    {

    }
    Singleton(const Singleton &) = delete;
    Singleton &operator=(const Singleton &) = delete;

};
```

##### 更为简洁懒汉单例模式：

```c++
class Singleton
{
public:
    static Singleton* getInstance()     //3.获取类的唯一实例对象的接口方法
    {
        //函数静态局部变量的初始化，在汇编指令上已经自动添加线程互斥指令了
        static Singleton instance;      //2.定义一个唯一的类的实例对象指针
        return &instance;
    }
private:
    Singleton()     //1.构造函数私有化
    {

    }
    Singleton(const Singleton &) = delete;
    Singleton &operator=(const Singleton &) = delete;

};


int main()
{
    Singleton *p1 = Singleton::getInstance();
    Singleton *p2 = Singleton::getInstance();
    Singleton *p3 = Singleton::getInstance();


    return 0;
}
```

#### 2.工厂模式：

##### 简单工厂模式：

这个就可以看作是一个很厉害的工厂，也就是什么都会制作的工厂，下面有很多经销商

把对象的创建封装在一个接口函数里面，通过传入不同的标识，返回创建的对象
		客户不用自己负责new对象，不用了解对象创建的详细过程
		提供创建对象实例的接口函数不闭合，不能对修改关闭

```c++
class Car
{
public:
    Car(string name) : _name(name)
    {

    }
    virtual void show() = 0;
protected:
    string _name;
};

class Bmw : public Car
{
public:
    Bmw(string name) : Car(name)
    {

    }
    void show()
    {
        cout<<"获得一辆宝马"<<" "<<_name<<endl;
    }
};

class Audi : public Car
{
public:
    Audi(string name) : Car(name)
    {

    }
    void show()
    {
        cout<<"获得一辆奥迪"<<" "<<_name<<endl;
    }
};

enum CarType
{
    BMW , AUDI
};
class SimpleFactory
{
public:
    Car* createCar(CarType ct)
    {
        switch (ct)
        {
        case BMW:
            return new Bmw("X1");
        case AUDI:
            return new Audi("A6");
        default:
            cerr<<"传入参数不对"<<ct<<endl;
            break;
        }
    }
};

int main()
{
    unique_ptr<SimpleFactory> factory(new SimpleFactory());
    unique_ptr<Car> p1(factory->createCar(BMW));
    unique_ptr<Car> p2(factory->createCar(AUDI));

    p1->show();
    p2->show();
    return 0;
}
```

##### 工厂模式：

这个与简单工厂的区别是，这个工厂模式的实现运用了软件的开闭原则

这个可以看作有一个根工厂，下面有各种车企的总工厂，在车企的总工厂下面又有经销商

**优点**：

1. **符合开闭原则**：新增产品时，只需要增加对应的工厂类，不需要修改原有代码，降低了引入 bug 的风险。
2. **单一职责**：每个具体工厂只负责生产一种产品。
3. **解耦**：客户端只依赖抽象工厂和抽象产品接口，不关心具体实现。

**缺点**：

1. **类的数量爆炸**：每增加一个产品，就得增加一个产品类 + 一个工厂类。如果有 100 种车，就会有 100 个工厂类，代码量激增。
2. **增加了系统的抽象性**：理解起来比简单工厂稍微复杂一点。

```c++
class Car
{
public:
    Car(string name) : _name(name)
    {

    }
    virtual void show() = 0;
protected:
    string _name;
};

class Bmw : public Car
{
public:
    Bmw(string name) : Car(name)
    {

    }
    void show()
    {
        cout<<"获得一辆宝马"<<" "<<_name<<endl;
    }
};

class Audi : public Car
{
public:
    Audi(string name) : Car(name)
    {

    }
    void show()
    {
        cout<<"获得一辆奥迪"<<" "<<_name<<endl;
    }
};

class Factory
{
public:
    virtual Car* createCar(string name) = 0;
};

class BmwFactory : public Factory
{
public:
    Car* createCar(string name)
    {
        return new Bmw(name);
    }
};

class AudiFactory : public Factory
{
public:
    Car* createCar(string name)
    {
        return new Audi(name);
    }
};

int main()
{
    unique_ptr<Factory> bmwfty(new BmwFactory());
    unique_ptr<Factory> audifty(new AudiFactory());
    unique_ptr<Car> p1(bmwfty->createCar("X8"));
    unique_ptr<Car> p2(audifty->createCar("A6"));
    return 0;
}
```

##### 抽象工厂模式：

**一次生产一系列的产品**  		产品簇

抽象工厂使得不像工厂模式那样，一个工厂只生产一个产品，而是生产多个产品

**抽象工厂非常适合“产品等级结构稳定，但产品族经常变化”的场景。** 就像汽车（零件种类固定：底盘、发动机、轮胎，但品牌/型号不断推新）。如果零件本身（种类）频繁变动，就不适合用抽象工厂了。

```c++
//系列产品1
class Car
{
public:
    Car(string name) : _name(name)
    {

    }
    virtual void show() = 0;
protected:
    string _name;
};

class Bmw : public Car
{
public:
    Bmw(string name) : Car(name)
    {

    }
    void show()
    {
        cout<<"获得一辆宝马"<<" "<<_name<<endl;
    }
};

class Audi : public Car
{
public:
    Audi(string name) : Car(name)
    {

    }
    void show()
    {
        cout<<"获得一辆奥迪"<<" "<<_name<<endl;
    }
};

//系列产品2
class Light
{
public:
    virtual void show() = 0;
};

class BmwLight : public Light
{
public:
    void show()
    {
        cout<<"BMW Light"<<endl;
    }
};

class AudiLight : public Light
{
public:
    void show()
    {
        cout<<"Audi Light"<<endl;
    }
};

class AbstractFactory
{
public:
    virtual Car* createCar(string name) = 0;
    virtual Light* createCarLight() = 0;
};

class BmwFactory : public AbstractFactory
{
public:
    Car* createCar(string name)
    {
        return new Bmw(name);
    }
    Light* createCarLight()
    {
        return new BmwLight();
    }
};

class AudiFactory : public AbstractFactory
{
public:
    Car* createCar(string name)
    {
        return new Audi(name);
    }
    Light* createCarLight()
    {
        return new AudiLight();
    }
};

int main()
{
    unique_ptr<AbstractFactory> bmwfty(new BmwFactory());
    unique_ptr<AbstractFactory> audifty(new AudiFactory());
    unique_ptr<Car> p1(bmwfty->createCar("X8"));
    unique_ptr<Light> p3(bmwfty->createCarLight());
    unique_ptr<Car> p2(audifty->createCar("A6"));
    unique_ptr<Light> p4(audifty->createCarLight());
    p1->show();
    p2->show();
    p3->show();
    p4->show();
    return 0;
}
```

### 结构型模式

如何**组合类和对象**形成更大的结构

#### 1.代理模式

![image-20261203210642563](c++笔记.assets/image-20261203210642563-17963032037691.png)

```c++
#include <iostream>
#include <thread>
#include <queue>
#include <mutex>
#include <memory>
#include <list>
#include <string>
using namespace std;

//老板类
class VideoSide
{
public:
    virtual void freeMovie() = 0;
    virtual void vipMovie() = 0;
    virtual void ticketMovie() = 0;

    virtual ~VideoSide() = default;
};

//委托类
class FixBugSide : public VideoSide
{
public:
    virtual void freeMovie()
    {
        cout<<"免费观看电影"<<endl;
    }
    virtual void vipMovie()
    {
        cout<<"vip观看电影"<<endl;
    }
    virtual void ticketMovie()
    {
        cout<<"用券观看电影"<<endl;
    }
};

//代理类
class FreeVideoSiteProxy : public VideoSide
{
public:
    FreeVideoSiteProxy() { pVideo = new FixBugSide; }
    ~FreeVideoSiteProxy() { delete pVideo;}
    virtual void freeMovie()
    {
        pVideo->freeMovie();
    }
    virtual void vipMovie()
    {
        cout<<"权限不足"<<endl;
    }
    virtual void ticketMovie()
    {
        cout<<"权限不足"<<endl;
    }
private:
    VideoSide *pVideo;
};

class VipVideoSiteProxy : public VideoSide
{
public:
    VipVideoSiteProxy() { pVideo = new FixBugSide; }
    ~VipVideoSiteProxy() { delete pVideo;}
    virtual void freeMovie()
    {
        pVideo->freeMovie();
    }
    virtual void vipMovie()
    {
        pVideo->vipMovie();
    }
    virtual void ticketMovie()
    {
        cout<<"权限不足"<<endl;
    }
private:
    VideoSide *pVideo;
};

int main()
{
    //客户直接访问代理对象
    unique_ptr<VideoSide> v(new FreeVideoSiteProxy());
    v->freeMovie();
    v->vipMovie();
    unique_ptr<VideoSide> v1(new VipVideoSiteProxy());
    v1->freeMovie();
    v1->vipMovie();
    return 0;
}
```

#### 2.装饰器模式

如果给每一个类型添加大致相同的功能，则如下图一样，每一个类要添加两个子类，那总共要添加 6 个		子类

![装饰器思想](c++笔记.assets/image-20261204154003005-17963700785261.png)

改进后：在另一个抽象类中添加额外的功能，而不在原来的类中添加，这样达到了软件开发的开闭原则

![image-20261205114336240](c++笔记.assets/image-20261205114336240-17964422179961.png)

```c++
#include <iostream>
#include <thread>
#include <queue>
#include <mutex>
#include <memory>
#include <list>
#include <string>
using namespace std;

class Car 
{
public:
    virtual void show() = 0;
    virtual ~Car() = default;
};

class BMW : public Car
{
public:
    void show()
    {
        cout<<"这是宝马，基本配置有："<<endl;
    }
};

class Audi : public Car
{
public:
    void show()
    {
        cout<<"这是奥迪，基本配置有："<<endl;
    }
};

class Benz : public Car
{
public:
    void show()
    {
        cout<<"这是奔驰，基本配置有："<<endl;
    }
};

//装饰器的基类
class CarDecorator : public Car
{
public:
    CarDecorator(Car *pcar) : _pcar(pcar)
    {

    }
protected:
    Car *_pcar;
};

class ConstantDecorator01 : public CarDecorator
{
public:
    ConstantDecorator01(Car* pcar) : CarDecorator(pcar) {}
    void show()
    {
        _pcar->show();
        cout<<"定速巡航,"<<endl;
    }
};

class ConstantDecorator02 : public CarDecorator
{
public:
    ConstantDecorator02(Car* pcar) : CarDecorator(pcar) {}
    void show()
    {
        _pcar->show();
        cout<<"自动刹车,"<<endl;
    }
};

class ConstantDecorator03 : public CarDecorator
{
public:
    ConstantDecorator03(Car* pcar) : CarDecorator(pcar) {}
    void show()
    {
        _pcar->show();
        cout<<"车道偏离,"<<endl;
    }
};


int main()
{
    Car* car = new BMW();                       // BMW 对象: vptr → BMW虚表[0]=BMW::show
    Car* d1  = new ConstantDecorator01(car);    // 01 对象:  vptr → 01虚表[0]=01::show
    Car* d2  = new ConstantDecorator02(d1);     // 02 对象:  vptr → 02虚表[0]=02::show
    Car* d3  = new ConstantDecorator03(d2);     // 03 对象:  vptr → 03虚表[0]=03::show

    d3->show();

    delete d3;
    delete d2;
    delete d1;
    delete car;
    
    return 0;
}
```

#### 3.适配器模式：

```c++
#include <iostream>
#include <thread>
#include <queue>
#include <mutex>
#include <memory>
#include <list>
#include <string>
using namespace std;

//电脑  --》  投影仪

class VGA
{
public:
    virtual void play() = 0;
};

//投影类
class TV01 : public VGA
{
public:
    void play()
    {
        cout<<"通过VGA接口连接投影仪,进行视频播放"<<endl;
    }
};

//电脑类
class Computer
{
public:
    void playVideo(VGA *pvga)
    {
        pvga->play();
    }
};

/*
方法1：换一个支持HDMI接口的电脑，这个就叫代码重构
方法2：买一个转换头（适配器），能够把VGA信号转成HDMI信号，这个叫添加适配器类
*/

//情景：进了一批新的投影仪，但是新的投影仪都是只支持HDMI接口
class HDMI
{
public:
    virtual void play() = 0;
};

class TV02 : public HDMI
{
public: 
    void play()
    {
        cout << "通过HDMI接口连    接投影仪，进行视频播放"<< endl;
    }

};

class VGAtoHDMIAdapter : public VGA 
{
public:
    VGAtoHDMIAdapter(HDMI * Hdmi) : _pHdmi(Hdmi) {}
    void play()
    {
        _pHdmi->play();
    }
private:
    HDMI *_pHdmi;
};

int main()
{
    Computer *p;
    p->playVideo(new VGAtoHDMIAdapter(new TV02()));
    return 0;
}
```

### 行为型模式：

主要关注的是对象之间的通信

#### 1.观察者模式

观察者-监听者模式（发布订阅模式）主要关注的是对象的一对多的关系，也就是说多个对象都依赖于一个对象，当该对象的状态发生改变时，其他对象都能收到相应的通知

```c++
#include <iostream>
#include <thread>
#include <queue>
#include <mutex>
#include <memory>
#include <list>
#include <unordered_map>
#include <string>
using namespace std;


//一组数据(数据对象) ===>>   曲线图(对象1)/柱状图(对象2)/圆饼图(对象3)
//当数据对象发生改变时，对象1、对象2、对象3应该收到相应的通知

//观察者抽象类
class Observer
{
public:
    virtual void handle(int msgid) = 0;
};

class Observer1 : public Observer
{
public:
    void handle(int msgid)
    {
        switch (msgid)
        {
        case 1:
            cout<<"Observer recv 1 msg"<<endl;
            break;
        case 2:
            cout<<"Observer recv 2 msg"<<endl;
            break;
        default:
            cout<<"bserver recv unkonw msg"<<endl;
            break;
        }
    }
};

class Observer2 : public Observer
{
public:
    void handle(int msgid)
    {
        switch (msgid)
        {
        case 2:
            cout<<"Observer recv 2 msg"<<endl;
            break;
        case 3:
            cout<<"Observer recv 3 msg"<<endl;
            break;
        default:
            cout<<"bserver recv unkonw msg"<<endl;
            break;
        }
    }
};

class Observer3 : public Observer
{
public:
    void handle(int msgid)
    {
        switch (msgid)
        {
        case 1:
            cout<<"Observer recv 1 msg"<<endl;
            break;
        case 2:
            cout<<"Observer recv 2 msg"<<endl;
            break;
        case 3:
            cout<<"Observer recv 3 msg"<<endl;
            break;
        default:
            cout<<"bserver recv unkonw msg"<<endl;
            break;
        }
    }
};

class Subject
{
public:
    void addObserver(Observer *obser , int msgid)
    {
        _map[msgid].push_back(obser);
    }

    //当主题进行改变时，通知相应的观察者对象处理事件
    void dispatch(int msgid)
    {
        auto it = _map.find(msgid);
        if(it != _map.end())
        {
            for(Observer *pObser : it->second)
            {
                pObser->handle(msgid);
            }
        }
    }
private:
    unordered_map<int , list<Observer *>> _map;
};

int main()
{
    Subject subjuct;
    Observer1 *p1 = new Observer1();
    Observer2 *p2 = new Observer2();
    Observer3 *p3 = new Observer3();

    subjuct.addObserver(p1,1);
    subjuct.addObserver(p1,2);
    subjuct.addObserver(p2,2);
    subjuct.addObserver(p2,3);
    subjuct.addObserver(p3,1);
    subjuct.addObserver(p3,2);
    subjuct.addObserver(p3,3);

    subjuct.dispatch(3);
    return 0;
}
```



## 六:面向对象编程实践 

### 	1.深度遍历搜索迷宫路径

### 	2.广度遍历搜索迷宫路径找最短路径

### 	3.大数加减法

### 	4.海量数据查重以及求top k问题

### 	5.数字化男女匹配问题

## 七:校招C++面经讲解

## 八:应聘C++研发岗简历该怎么写













  
