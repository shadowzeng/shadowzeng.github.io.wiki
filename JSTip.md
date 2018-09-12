#### 关于webpack
```
按需加载
```


#### 关于Nodejs
```
1. 三大特点
    ● 单线程
    ● 非阻塞IO
    ● 事件驱动

nextTick
Nodejs除了web开发还能干啥
```

#### 关于require
```
require('path')时具体做了什么
（1）先从缓存中读取
（2）如果path最后不是以'/'结尾
    a. 如果是一个文件（带.js后缀），则直接获取真实路径
    b. 如果是一个目录，则读取该目录下的package.json文件中main属性指向的文件路径
    c. 如果没有读到，那么尝试在路径后依次加上.js，.json和.node后缀读取
（3）如果依然不存在，则尝试读取该目录下的index.js，index.json和index.node
（4）若解析路径成功，则将解析到的文件名缓存起来，下次require同样的文件就不需要再解析
（5）若读到js文件，则进行加载并运行

Node.js是根据模块所在路径来缓存模块的，如果路径不同，但是文件相同，那么还是会被加载两次

每一次require，都会把new一个Module，并且把这个Module添加到当前模块的children中，并且返回新建的Module对象的exports


require.ensure
CommonJS规范中有定义require.ensure语法，webpack实现了它，作用是可以在打包的时候进行代码分片，并异步加载分片后的代码。
    require.ensure([],function(require){
        var a = require('./a');  // a.js会被打包为单独的一个文件
    });


```

#### AMD/CommonJS/CMD/ES6
https://github.com/amdjs/amdjs-api/wiki/require-(%E4%B8%AD%E6%96%87%E7%89%88)
```
1. AMD模块

模块定义// a.js
define(function(require){
    var b = require('b');  // b.js，使用局部require方法引用模块
    require(['a', 'b'], function (a, b) {
        //modules a and b are now available for use.
    });
    return {}
});

注意：
（1）模块名不需要'.js'后缀

2. CommonJS模块（Nodejs）
编写js文件，在其中module.exports = {}，即定义了一个模块
可以使用var a = require('a')加载模块，即返回模块exports的对象

注意：
（1）模块只在第一次加载时运行一次，然后结果缓存，后面在读取只读缓存，要让模块在运行，必须清除缓存
（2）在NodeJs中，require时如果是目录路径，那么首先判断该目录下有没有package.json文件，有的话就使用其中main属性指定的文件来定义模块；如果没有package.json文件，那么再看有没有index.js文件，有则用其定义模块

3. ES6模块
import引入模块
export导出接口
https://blog.csdn.net/baidu_31333625/article/details/53980302

注意：
（1）ES6在编译时就能确定模块依赖关系，而CommonJS是在运行时确定
（2）CommonJS是运行时加载，直接加载整个模块，生成对象，再从对象上读取方法或属性，这是一个同步过程；ES6是编译时加载，可以指定加载模块的某个输出值，而不一定是加载整个模块，若要加载整个，则
    import * as xxx from './xxx.js'
（3）CommonJS适用于服务器环境（js文件都在本地引用），而浏览器上则不适用，所以就有了AMD，AMD还允许输出兼容CommonJS规范的模块
    
```

#### ES6新特性
```
var实现let
箭头函数中的this
...操作
```
#### 关于Promise
```

```

#### 关于前端性能优化
```

```

#### 关于页面缓存
https://segmentfault.com/a/1190000012057010
```
如何实现

H5新增：webstorage是本地存储，存储在客户端，包括localStorage和sessionStorage
而cookie是服务端生成的暂时存放在客户端的数据，且会随着http请求传递，cookie可以设置过期时间


localStorage生命周期是永久，这意味着除非用户显示在浏览器提供的UI上清除localStorage信息，否则这些信息将永远存在。存放数据大小为一般为5MB,而且它仅在客户端（即浏览器）中保存，不参与和服务器的通信

sessionStorage仅在当前会话下有效，关闭页面或浏览器后被清除。存放数据大小为一般为5MB,而且它仅在客户端（即浏览器）中保存，不参与和服务器的通信。源生接口可以接受，亦可再次封装来对Object和Array有更好的支持


cookie在浏览器和服务器端来回传递数据，而localStorage和sessionStorage不会自动把数据发送给服务器，仅会保存在本地
sessionStorage不跨窗口，在另外一个窗口打开sessionStorage就不存在了，它只在当前窗口有效，而cookie和localStorage都是跨窗口的，即使浏览器的窗口关闭，这两个值还是存在的

不同浏览器无法共享localStorage或sessionStorage中的信息。相同浏览器的不同页面间可以共享相同的 localStorage（页面属于相同域名和端口），但是不同页面或标签页间无法共享sessionStorage的信息。这里需要注意的是，页面及标 签页仅指顶级窗口，如果一个标签页包含多个iframe标签且他们属于同源页面，那么他们之间是可以共享sessionStorage的

生命期为只在设置的cookie过期时间之前一直有效，即使窗口或浏览器关闭。 存放数据大小为4K左右 。有个数限制（各浏览器不同），一般不能超过20个。与服务器端通信：每次都会携带在HTTP头中，如果使用cookie保存过多数据会带来性能问题。但Cookie需要程序员自己封装，源生的Cookie接口不友好

使用场景：
localStorage可以用来统计页面访问次数。
sessionStorage可以用来统计当前页面元素的点击次数。
cookie一般存储用户名密码相关信息，一般使用escape转义编码后存储。

localStorage、sessionStorage、Cookie共同点：都是保存在浏览器端，且同源的


localStorage.setItem("key","value");//以“key”为名称存储一个值“value”
localStorage.getItem("key");//获取名称为“key”的值
localStorage.removeItem("key");//删除名称为“key”的信息。
localStorage.clear(); //清空localStorage中所有信息

window.localStorage.setItem/getItem
window.sessionStorage.setItem/getItem
window.document.cookie   为"key=value;key=value"形式的字符串
```

#### 关于http
```
1. 基于TCP的应用层协议，规定了客户端和服务端数据的传输格式和交互行为
2. 可用来传输文本和二进制数据
2. 请求报文由请求行、请求头、请求体组成，每个末尾都有回车换行，请求头和请求体之间有个空行
    GET /url HTTP/1.1
    Key: value
    
    body
2. 请求行由方法、url路径、协议版本组成
2. 响应报文由状态行、响应头、响应体组成
    HTTP/1.1 200 OK
    Key: value
    
    body
2. 状态行包括HTTP版本、状态码和状态解释短语
2. 无状态的
2. GET用于获取，POST用于传输
2. 200表示请求处理成功；
2. 301与302
2. 304表示客户端缓存了目标资源，但不确定该资源是否是最新的就会发送一个条件请求（请求头中有两个字段，其中包含了上次服务器返回响应头中的Date日期），服务端会依据字段判断该资源是否最新，如果是最新的就返回304，就没有响应体了。客户端收到304响应后就会从本地缓存中读取
```

#### cookie和session
```
1. 由于http协议的无状态性，客户端在第二次和服务端建立连接时，服务端并不会知道该客户上次访问过

2. cookie是在服务端生成的？在客户端请求后，服务端返回时携带的（请求头中的Set-Cookie字段）临时存储在客户端的数据，后面客户端再请求则会携带cookie（请求头中的Cookie字段），服务端就能识别客户端身份

3. 单点登录原理后端生成一个 session ID，设置到cookie，后面所有请求浏览器都会带上cookie，然后服务端从cookie获取 session ID，查询到用户信息（保持登录的关键不是cookie，而是通过cookie 保存和传输的 session ID，本质是能获取用户信息的数据）

4. 单点登录若cookie被禁用了，除了cookie，还常用 HTTP 请求头来传输session ID。但这个请求头浏览器不会像cookie一样自动携带，需手工处理
```
#### jQuery插件
```
(function(window){
    var jQuery = function(select,context){
        return new jQuery.fn.init(selector, context);
    }
    
    jQuery.fn = jQuery.prototype = {
        init: function(){}
        ...
    };
    
    jQuery.extend = jQuery.fn.extend = function(){};
    
    if(!noGlobal){
        window.jQuery = window.$ = jQuery;
    }
    
    return jQuery
})(window);

```
```
从代码可知$.extend和$.fn.extend实现是相同的，但是功能不一样
$.extend可用来扩展jQuery类自身的静态属性和静态方法
$.fn.extend用来扩展jQuery对象原型的属性和方法

$.extend 给类添加新的全局函数，用于类级别的插件开发
$.fn.extend 给对象添加新的函数，用于对象级别的插件开发

类级别的插件开发形式
$.extend({
    myFunc:function(){};
});
调用： $.myFunc();

对象级别的插件开发形式
(function($){
    $.fn.pluginName = function(options{
        var defaults = {color: 'red'};
        var opts = $.extend(defaults,options);
        ...
    }
})(jQuery);
插件调用: $('#id').pluginName();
```

#### iframe与window
```
每个html中会有一个全局的window对象
页面中通过iframe引入的新页面时会为其单独创建一个window对象

window.parent 指向父级window
window.top    指向最顶层父窗口window
window.self   指向自身window
window.opener 如果是被其他窗口调用open方法打开的，那么opener指向该窗口

顶层html中window、window.self、window.parent、window.top都是同一个

子页面可通过parent来访问父页面的变量和方法，如parent.document、parent.method（注意父子页面要在同一个域中，需要发布，本地file://访问不行）
iframe标签指定了name属性时，如值为child，父页面可通过child访问子页面变量，父页面中window.frames是伪数组？表示该页面中iframe集合，如window.frames[0]则指向第一个iframe的window


注意：父页面要能调用iframe中的变量，得等到iframe页面的js加载完成才行
而实际是先执行父页面的js，再执行iframe的js
尝试引入jquery，使用$(document).ready(function(){});
但是$(document).ready是在DOM结构渲染完成后就调用（此时有些图片src、iframe的src还未加载，iframe的js自然也没执行）

用window.onload = function(){}就可以

通常iframe中的js来自另一个应用
由于父页面和iframe可以互相访问变量，那么可以将iframe中的相关函数赋给父页面中的变量，在父页面中调用iframe中的函数来操作iframe中的内容

也即iframe中的js里面提供相应的函数作为接口，同时提供绑定函数
父页面在加载iframe的js时，iframe中触发绑定函数，将函数绑定到父页面的变量中

为父页面和iframe都定义一个变量，包含一个pageId属性指明是哪个html页面

在加载iframe是将这个pageId传入，那么iframe就知道该将函数绑定到那个页面上了


A页面需要调用其下B iframe中引入的js的方法
Bjs提供对自身dom操作相关的函数

AB都引入一个event.js，该js用于创建一个全局对象Scene（用于存储事件及事件处理，提供事件注册，事件触发，事件解绑），因此A和B中都存在这样一个对象，且其下有pageId属性来标识

A在引入B iframe时时传入A的pageId
Bjs在获取到这个pageId后，调用自身scene.on来注册自己提供的函数，on函数会判断pageId，如果等于自身iframe的pageId则直接注册到自身页面，如果不等于自身iframe，则通过window.parent向上查找，直到找到哪个父window中scene对象的pageId等于该pageId

A既然传的自身的pageId，那么Bjs的函数都注册到了A的scene下

那么A页面中通过scene.fire触发事件时，就在自身scene对象中找到相应的事件响应，即Bjs中的函数

因此实现A调用B中js的方法来操作B页面

```


#### 关于设计模式
```

```


#### 关于JS单线程和Event Loop事件循环
https://www.imooc.com/article/23381
```

setTimeout
Promise
process.nextTick
```
#### 关于内存泄露
https://juejin.im/post/59ca19ca6fb9a00a42477f55
```

```


#### 关于作用域和执行上下文
```
1. js是采用静态作用域（词法作用域），函数的作用域在函数定义时就确定了（并不是在函数调用的时候确定，即动态作用域）
    var value = 1;
    function foo() {
        console.log(value);
    }
    function bar() {
        var value = 2;
        foo();
    }
    bar();  // 打印出1

2. js代码运行环境有三种：（1）全局级别的代码；（2）函数级别的代码；（3）eval的代码
3. 执行上下文代表当前代码的运行环境和作用域
4. 由于js是单线程的，某一时刻只有一个事件被激活处理，存在执行上下文堆栈，最先进入的是全局的执行上下文（包含windows对象的作用域）
5. 当调用一个函数时，会创建新的执行上下文（即便是调用自身），并压入到执行上下文堆栈顶部
6. 只有唯一的一个全局上下文
7. 上下文的创建，包括
    （1）变量对象（Variable Object，VO）：当前上下文中的变量和函数声明
    （2）作用域链
    （3）this

    
    全局上下文和函数上下文的VO稍有不同，在函数上下文中用活动对象Activation Object（AO）作为VO，包括函数中的变量和函数声明，还包括特殊对象arguments
8. 当查找变量时，会从当前上下文的变量对象VO中查找，没有找到的话就从父级（词法层面的父级）上下文中查找，一直找到全局上下文的变量对象（即全局对象），这样由多个执行上下文的变量对象构成的链表就是作用域链
    function foo() {
        function bar() {
            ...
        }
    }
    foo.[[scope]] = [
      globalContext.VO
    ];
    bar.[[scope]] = [
        fooContext.AO,
        globalContext.VO
    ];
当函数激活时，进入函数上下文，创建 VO/AO 后，就会将活动对象添加到作用链的前端

    

回到1中的例子
由于是静态作用域，在函数bar执行前，就有全局作用域链，其中变量对象是全局对象的属性
globalScopeChain={
  VO:{
    value:1,
    foo:[function],
    bar:[function]
  }
};
fooSchopeChain=[globleSchipeChain]
barSchopeChain=[globleSchipeChain]
调用bar函数后，进入bar函数的执行环境，创建活动对象AO，并置于作用域链前端
barSchopeChain={
    AO: {value:2,arguments:[]},
    VO: {value:1,foo:[function],bar:[function]}
}
再调用foo函数后，进入foo函数的执行环境，创建活动对象AO，并置于作用域链前端
{
    AO: {arguments:[]},
    VO: {value:1,foo:[function],bar:[function]}
}

foo函数的父级作用域是全局的，而不是bar函数，因为foo函数定义在全局环境
寻找变量优先在活动对象AO中找，找不到再去scopeChain

如果foo函数直接定义在bar函数内部，那么就打印2
函数的作用域基于函数创建的位置
```
#### 关于变量提升
```
1. 函数执行时先进行变量提升，再执行具体语句
2. 变量声明才提升，变量赋值不提升
3. 函数声明先提升，一般变量后提升
4. 通过赋值给变量的函数（如var a = function test(){})不会提升 


(function(){
    console.log(typeof foo);
    console.log(typeof bar);
    
    var foo = 'hello';
    var bar = function(){return 'world';};
    
    function foo(){return 'zeng';};
    console.log(typeof foo);
}());
输出：
function
undefined
string
解释：
1. 先提升foo函数声明，foo为函数类型
2. 再提升var foo，该foo为undefined，因此foo仍旧为函数类型，继续提升var bar，为undefined
3. 变量提升完成后，执行语句，typeof foo为函数，typeof bar为undefined
4. 执行foo = 'hello'; 覆盖之前的函数声明，变为string，因此最后typeof foo为string

```

#### 关于document对象
```
document.createDocumentFragment()
创建了一虚拟的节点对象，节点对象包含所有属性和方法
可用来提取文档的一部分，改变，增加，或删除某些内容及插入到文档末尾

使用createDocumentFragment是创建一个文档碎片，可以把所有需要新增加的节点附在其上，然后再一次性添加到document中，只需刷新一次页面
而单独使用createElement插入多个新节点然后appendChild则需多次刷新，效率低

这也是达到性能优化的一个点

```


#### 关于dom事件
```
DOM0级模型（原始事件模型，在该模型中，事件不会传播，即没有事件流的概念 这种方式所有浏览器都兼容，但是逻辑与显示并没有分离）
    HTML代码中直接绑定:  <input type="button" onclick="fun()">
    通过JS代码指定属性值:  var btn = document.getElementById('.btn');  btn.onclick = fun; （移除监听函数：btn.onclick = null;）

DOM2级模型（W3C标准模型，现代浏览器(除IE6-8之外的浏览器)都支持该模型，事件共有三个过程：事件捕获、事件处理、事件冒泡）
    通过addEventListener函数添加:   var btn = document.getElementById('.btn');
                                    btn.addEventListener(‘click’, showMessage, false);
                                    btn.removeEventListener(‘click’, showMessage, false);
    
    addEventListener(eventType, handler, useCapture);
    eventType指定事件类型(不要加on)
    handler是事件处理函数
    useCapture是一个boolean用于指定是否在捕获阶段进行处理
    true表示事件处理在捕获阶段，false表示事件处理在冒泡阶段
    默认为false，与IE浏览器保持一致。


注意：
（1）有三种绑定事件的方式，添加事件标签、DOM对象添加onclick属性、DOM对象调用addEventListener方法
（2）通过在HTML代码中添加事件标签的方式中，事件响应中this值是windows对象，且该方式绑定的事件只在事件流的冒泡阶段被处理？（通过添加onclick属性也是只在冒泡阶段处理）

<input type="button" onclick="test()">  function test(){}   // test中的this为window对象
<input type="button" onclick="test(this)">  function test(o){}  // 在onclick属性值中传入的this才是DOM对象
<input type="button" id="test">  document.getElementById('test').onclick = function(){}  // 这种方式的响应中this也是DOM对象


常用事件
onchange 事件在内容改变（两次内容有可能还是相等的）且失去焦点时触发
oninput 事件是 IE 之外的大多数浏览器支持的事件，在 value 改变时触发，实时的，即每增加或删除一个字符就会触发，然而通过 js 改变 value 时，却不会触发
onpropertychange 事件却是实时触发，即每增加或删除一个字符就会触发，通过 js 改变也会触发该事件，但是该事件 IE 专有
onpropertychange 事件是任何属性改变都会触发的，而 oninput 却只在 value 改变时触发，oninput 要通过 addEventListener() 来注册

```

#### 关于异步实现
```

```


#### 关于跨域
```
由于浏览器同源策略的限制，XmlHttpRequest只允许请求当前源（协议+域名+端口）下的资源（静态资源文件或api服务）

为什么存在同源策略？

跨域请求和Ajax技术都会极大地提高页面的体验，但同时也会带来安全的隐患，其中最主要的隐患来自于CSRF（Cross-site request forgery）跨站请求伪造


如果要进行跨域请求，有如下几种方式：
（1）JSONP（JSON with Padding）方式
（2）CORS（Cross-Origin Resource Sharing，跨域资源共享）方式
（3）使用代理，如在后台进行代理转发，或使用Nginx反向代理

关于JSONP
------------------
https://blog.csdn.net/hansexploration/article/details/80314948
虽然采用xmlhttprequest时存在跨域，但是发现在script标签中请求js资源时（其他包含src属性的元素也是）却不受跨域影响（xhr直接请求js文件不跨域？）

因此可以将返回的数据封装在js格式的文件中，恰巧我们已经知道有一种叫做JSON的纯字符数据格式可以简洁的描述复杂数据，更妙的是JSON还被js原生支持，所以在客户端几乎可以随心所欲的处理这种格式的数据，这就是JSONP

web客户端通过与调用脚本一模一样的方式，来调用跨域服务器上动态生成的js格式文件


缺点：
JSONP是一种脚本注入(Script Injection)行为，所以有一定的安全隐患
由于是通过script标签请求，因此只支持GET形式


关于CORS
--------------------
CORS需要浏览器和服务器同时支持
CORS原理只需要向响应头header中注入Access-Control-Allow-Origin，这样浏览器检测到header中的Access-Control-Allow-Origin，则就可以跨域操作了
支持GET，POST等各类HTTP请求，JSONP的优势在于支持老式浏览器，以及可以向不支持CORS的网站请求数据
CORS实现起来比较简单，但是缺点是支持浏览器有限，IE浏览器不能低于IE10

若使用NodeJs+express，则
app.all('/blog/*', function (req, res, next) {
    res.header('Access-Control-Allow-Origin', req.headers.origin || '*');
    res.header('Access-Control-Allow-Headers', 'Content-Type,Content-Length, Authorization,\'Origin\',Accept,X-Requested-With');
    res.header('Access-Control-Allow-Methods', 'GET, POST, OPTIONS, PUT, PATCH, DELETE');
    res.header('Access-Control-Allow-Credentials', true);
    res.header('X-Powered-By', ' 3.2.1');
    res.header('Content-Type', 'application/json;charset=utf-8');
    if (req.method === 'OPTIONS') {
        res.sendStatus(200);
    } else {
        next();
    }
});


```


#### 关于定时器动画
https://www.cnblogs.com/xiaohuochai/p/5777186.html
```

```

#### 深拷贝和浅拷贝
```
ES6中的Object.assign()
```


#### 关于闭包
```
1. 一个拥有许多变量和绑定了这些变量的环境的表达式（通常是一个函数）
2. 闭包使得在函数外部可以访问函数内部的局部变量
3. 一个闭包就是当一个函数返回时，一个没有释放资源的栈区
4. 闭包的用途：封装
    var foo = (function(){
        var name = "zeng";   // 类似于私有变量
        return {
            getName:function (){  //类似java中的get函数
                return name;
            },
            setName:function(newName){ //类似java中的set函数
                name = newName;
            }
        };
    }());


```

#### 关于Object.defineProperty
```
用来定义或修改这些内部属性描述，属性描述有两种：数据描述符(数据属性)和存取描述符(访问器属性)。
数据描述符是一个拥有可写或不可写值的属性，存取描述符是由一对 getter-setter 函数功能来描述的属性。

数据属性（数据描述符）
Object.defineProperty(obj,'name',{
    configurable: true,  // 是否能通过delete删除此属性，是否能修改属性描述，是否能把属性描述修改为访问器属性
    enumerable:true,  // 该属性是否可枚举，即是否通过for-in循环或Object.keys()返回属性
    writable:true,   // 是否可修改属性值
    value:undefined   // 该属性的值，默认undefined
});

访问器属性（存取描述符）
Object.defineProperty(obj,'name',{
    configurable: true,  // 同上
    enumerable:true,  //  同上
    set:function(){},   // set方法，对象属性赋值时调用
    get:function(){}   // get方法，访问对象属性时会调用
});

两种描述符不能混着设置
```
#### Object方法
```
使用Object.keys()遍历对象属性
或for-in循环
ES6新增  Object.assign()

Object.getPrototypeOf(obj)   获取对象的原型对象（一般不直接用.__proto__获取，因为有的浏览器里面没有__proto__属性）

使用var a = Object.create(null)创建的对象是完全空的，没有原型对象
而var b = {}，b有原型对象
```

#### 全局方法
```
parseInt(str,<radix>) // radix表示进制（2~36）
忽略radix时，0x开头 解析为十六进制； 0开头解析为八进制或十六进制； 1-9开头解析为十进制
如果第一个字符不能转换为数字，那么返回NaN
开头结尾允许存在空格
parseInt('09');  // 9
parseInt('0a');  // 0
parseInt('0xa'); // 11
parseInt('0x1',10);  // 0
parseInt(11,2);  //3
parseInt('011',2)  // 3
parseInt(011,2); // NaN  字面量的011会首先自动识别为八进制的9，而9是不能按2进制解析的

parseFloat(str)    // 注意只有一个参数
只解析开头是数字的部分，从第一个不是字符的位置往后都忽略，返回浮点数
如果第一个字符不能转换为数字，那么返回NaN

```
#### 关于 == 和 ===
```
null == undefined  // true
null === undefined  // false
null == NaN  // false
NaN === NaN   // false

var a = 'zeng';
var b = 'zeng';
a === b // true

a = {};
b = {};
a == b //false
a = [];
b = [];
a == b //false
```

#### 关于遍历
```
对象遍历
--------------
for in  自身属性+继承属性，可枚举，不含Symbol

Object.keys(obj) 自身属性，可枚举，不含Symbol
Object.getOwnPropertyNames(obj)   自身属性，包括不可枚举的
Reflect.ownKeys(obj)    自身属性，包括不可枚举，Symbol

obj.hasOwnProperty(key)会判断是否是自身属性



数组遍历
--------------
for循环
forEach
map
（ES6新增）for..of  可遍历各种类数组集合，可迭代对象(包括 Array, Map, Set, String, TypedArray，arguments 对象等等)
```


#### apply/call/bind
```
func.apply(object,array)
object即函数func执行时的this指向，array为执行func时的参数数组

func.call(object,arg1,arg2,..)
与apply功能相同，只是传入func的参数直接放在object后面

func.bind(object)
上述apply/call是执行func方法，而bind则是返回另一个方法，该方法内的this为传入的object

1. 如果object传null，则表示this指向全局window对象
2. 参数个数明确时，用call；个数不固定，则用apply
3. 常见应用
    Object.prototype.toString.call(obj) === '[object Array]'
    Array.prototype.slice.call(arguments)

var obj = {
    x: 81,
};
var foo = {
    getX: function() {
        return this.x;
    }
}
console.log(foo.getX.bind(obj)());  //81
console.log(foo.getX.call(obj));    //81
console.log(foo.getX.apply(obj));   //81

总结：
● apply/call/bind 三者都是用来改变函数的this对象的指向的；
● apply/call/bind 三者第一个参数都是this要指向的对象，也就是想指定的上下文；
● apply/call/bind 三者都可以利用后续参数传参；
● bind 是返回对应函数，便于稍后调用；apply/call则是立即调用
```

#### 字面量

```
7种
(1)空值：null
(2)布尔值：true,false
(3)数值：123（十进制）, 0123（八进制，或0o或0O开头，严格模式必须0o或0O开头），0x1f（十六进制，或0X开头），0b1101（二进制，或0B）开头，-3.13或2.14e10或.1e-10（浮点数，形式[(+|-)][digits][.digits][(E|e)[(+|-)]digits]）
(4)字符串值："abc"
(5)数组：[1,2,3]
(6)对象：{a:1,b:2}
(7)正则表达式: /abc/g

JavaScript的原始类型中包含了undefined和null；其中undefined是全局对象的一个属性，null是一个字面量
```
#### 关于类型判断
```
1. typeof
2. instanceof
3. Object.prototype.toString.call(xxx)

typeof
● 返回值有"number","boolean","string","object","function","undefined","symbol"（注意：是没有数组类型的）
● 操作在对象、数组、null上时返回"object"，因此判断是对象还是数组时不能用typeof
● typeof null = "object"，而null instanceof Object为false
● typeof(NaN)、typeof(Infinity)都返回"number"
● typeof(undefined)为"undefined"
● 注意：
        var str1 = new String();    
        var str2 = 'hello';         
        typeof str1 结果为"object"
        typeof str2 结果为"string"
        str1 instanceof String // true
        str2 instanceof String // false
        str1 instanceof Object // true
        str2 instanceof Object // false
        Object.prototype.toString.call(str1)  // '[object String]'
        Object.prototype.toString.call(str2)  // '[object String]'
        所以判断是否为字符串得用Object.prototype.toString
        
        var a1 = new Array();
        var a2 = [];
        typeof均为'object'
        instanceof Array均为true
        a2 instanceof Object // true

instanceof
● 调用形式: object instanceof constructor
● instanceof 运算符用来检测 constructor.prototype 是否存在于参数 object 的原型链上

Object.prototype.toString.call(xxx)
● 返回值有"[object Null]","[object Undefined]","[object Boolean]","[object Number]","[object String]","[object Array]","[object Object]","[object Function]","[object Symbol]","[object Date]","[object RegExp]"


数组的判断
● 使用instanceof Array会存在问题（在多个frame情况下？）
● arr.__proto__.constructor == Array，存在兼容问题，IE早期版本没有__proto__，在多个frame也有问题？
● 可使用Array.isArray(xxx) 或 Object.prototype.toString.call(xxx) === "[object Array]"

常用判断
判断是数值   typeof num  // 'number'
             isNaN(num)  // false  ?

注意
typeof 检查的是基本类型，而 instanceof 验证的是对象类型
typeof     返回值有 "number","boolean","string","object","function","undefined","symbol"
instanceof 返回值有 "Number","Boolean","String","Object","Function","Undefined","Symbol","Array",Null","Date","RegExp"
不能用typeof来判断是否是对象，因为null和数组都返回"object"

instanceof 的等效函数
function instanceof(object,constructor){
    let nextProto = object.__proto__;
    while (constructor !== null) {
        if (nextProto === constructor.prototype) {
            return true;
        }
        nextProto = nextProto.__proto__;
    }
    return false;
}


var f = function(){};
f instanceof Funciton //true
f instanceof Object // true
Object instanceof Function //true
Function instanceof Object //true
```

#### 字符串和数组
```
1. 都有indexOf方法，用于返回被查找元素首次出现的下标
2. 数组有reverse方法，而字符串没有，但是可以利用数组的reverse实现字符串反转
        var str = '12345';
        Array.prototype.map.call(str, function(x) {   //同时利用了call()方法
           return x;
        }).reverse().join('');
    或
        str.split("").reverse().join("")
3. 数组方法中splice、reverse、sort会改变原数组，slice，map，concat不会改变原数组
4. 数组转字符串join或toString，字符串转数组split
```


#### 字符串常用方法
```
str.substr(start,[length]);         返回从start开始，长度为length的子串，start为负值表示从尾部算起，-1表示最后一个字符
str.substring(from,[to]);           返回下标从from（包含）到to（不包含）的子串，from和to为非负整数，传负数则视为0

str.slice(start,[end]);             不改变原值
                                    返回下标从start（包含）到end（不包含）的字符串，负数表示从尾部算起，-1表示最后一个字符

str.concat(str1,str2,..)            不改变原值
                                    返回连接后的字符串
                                    
str.split([separator],[limit]);     不改变原值
                                    将字符串分隔为数组并返回，separator 分隔用的字符串或正则表达式，为''的话每个字符都被分割；limit 返回数组的最大长度

str.match(regexp);                  检索能够匹配正则表达式的字符串，返回匹配结果数组，数组内容依赖于regexp是否有全局标志g，没有匹配结果返回null

str.replace(oldStr,newStr);         不改变原值
                                    oldStr 需要被替换的字符串或正则表达式
                                    如果使用字符串，则只替换第一次匹配到的字符串，要全部替换，使用正则表达式带上全局标识g，如/zeng/g，/zeng/gi（i表示忽略大小写）
                                    没有replaceAll方法，可以通过正则表达式为String原型添加该方法
                                        String.prototype.replaceAll = function(search, replacement) {
                                            var target = this;
                                            return target.replace(new RegExp(search, 'g'), replacement);
                                        };
                                        
str.search(searchStr);              查找匹配的字符串或正则表达式的位置（下标位置，从0开始），没有找到返回-1


str.charAt(index)                   返回指定下标的字符
str.indexOf(searchStr,[start])      返回指定字符串首次出现的位置，没有找到则返回-1，start可规定开始检索的位置，忽略则从字符串首字符开始检索
```

#### 数组常用方法
```
arr.slice([start],[end])    不会改变原始数组
                            从已有数组中返回选定的元素，返回新数组（包含start，不包含end）
                            可提取字符串的某个部分，并以新的字符串返回被提取的部分
                            
                            应用：Array.prototype.slice.call(arguments) 或 Array.prototype.slice.call(arguments,0)   // 将伪数组argumengs转为数组
                            同样的，还有dom中childnodes也是伪数组，也可这样写[].slice.call(arguments);

arr.splice(i,n,[e1,e2,..])  会改变原有数组
                            用于插入、删除或替换元素
                            i 开始插入或删除的下标;  n  删除元素的个数;  [e1,e2,..] 添加的元素
                            如果删除了元素，则返回含有被删元素的数组

arr.shift()                 会改变数组
                            把数组的第一个元素删除，并返回第一个元素的值
                            
arr.unshift([e1,e2,..])     会改变数组
                            向数组开头添加多个元素，并返回新的长度
                            
arr.pop()                   会改变数组
                            删除最后一个元素，并返回删除的元素
                            
arr.push([e1,e2,..])        会改变数组
                            向数组末尾添加多个元素，并返回新的长度
                

arr.concat(arr1,arr2,..)    不会改变原始数组
                            连接多个数组，返回被连接数组的副本
                            参数可以是数组，也可以是具体的值

arr.join([separator])       不会改变原始数组
                            将所有元素转换为一个字符串返回，元素之间通过指定分隔符分隔，不指定默认为逗号（相当于toString？）
                            
arr.toString()              不改变原始数组
                            转为字符串，用逗号分隔，相当于重写了Object的toString？一般对象调用toString会返回"[object Object]"

arr.forEach(function(curValue, [index], [arr]), [thisValue])
该方法总返回undefined，不可链式调用

arr.map(function(curValue,[index],[arr]),[thisValue]);    
不会改变原始数组（如果不直接通过arr参数修改原数组）
通过传入的函数对数组元素依次逐一处理，返回处理后的新数组
curValue 当前遍历的元素值；index  当前元素值的索引； arr  当前处理的原始数组


arr.reduce(function(total, curentValue, [currentInde], [arr]), [initialValue])
接收一个函数作为累加器，数组中的每个值（从左到右）开始缩减，最终计算为一个值
total （第一次执行时为第一个元素值？往后就为上一次计算return的值） currentValue 第一次执行时为第二元素值？（作为当前元素）
如果传入了initialValue，那么第一次之行时total为initialValue，否则为第一个元素
使用reduce将数组flat

arr.reverse();   会改变数组
arr.sort(sortFunciton);  会改变数组

arr.indexOf(e);   返回元素第一次出现的下标（最后一次出现下标使用lastIndexOf）


pop/push/reverse/shift/sort/splice/unshift 会改变数组
```
#### 转换汇总
```
字符串转数组  str.split('');
数组转字符串  arr.join('');

十进制转二进制字符串  num.toString(2);

二进制字符串转十进制  parseInt(str,2);
```


#### 经典例题
```
["1","2","3"].map(parseInt);
返回[1, NaN, NaN]


数组填充默认值
Array.apply(null, Array(10)).map(() => 0);

使用new Array(length)生成的数组只有一个长度，值都是空的（本质是[,,,,,]形式，无法用map遍历


柯里化
把接受多个参数的函数变换成接受一个单一参数（最初函数的第一个参数）的函数，并且返回接受余下的参数而且返回结果的新函数
function curryIt(fn) {
    var argsNum = fn.length;
    var args = [];
    
    return function(arg){
        args.push(arg);
        if (args.length < argsNum){
            return arguments.callee;
        }else{
            return fn.apply(this,args);
        }
    }
}
```


#### 细节
```
num = num/2  num会变成小数
```



#### 文章收藏
https://www.jianshu.com/p/8cb0f25bc746
