# Bộ quy tắc này được viết dựa trên "Eslint5":http://eslint.org/docs/rules/.

## Các tham số 0, 1, 2 dùng để config tool ESlint.

####(#ý-nghĩa-của-các-tham-số). Ý nghĩa của các tham số:

* *0*: _ignore_
* *1*: _warning_
* *2*: _error_

### 1. Variables
#### init&#45;declarations: 1

Nên gán luôn giá trị lúc khởi tạo các biến trừ một số trường hợp bắt buộc.

<pre><code class="javascript"> function foo() {
    var bar   = 1;
    let baz   = 2;
    const qux = 3;
}
</code></pre>

#### no&#45;catch&#45;shadow: 2

Không được đặt tên biến trong @catch@ trùng với tên biến hoặc tên hàm đã tồn tại.

* *_incorrect_*

<pre><code class="javascript">
var err = 'x';
try {
    throw 'problem';
} catch (err) {

}

function err() {
    // ...
};

try {
    throw 'problem';
} catch (err) {

}
</code></pre>

* *_correct_*

<pre><code class="javascript">
var err = 'x';
try {
    throw 'problem';
} catch (e) {

}

function err() {
    // ...
};

try {
    throw 'problem';
} catch (e) {

}
</code></pre>

#### no&#45;delete&#45;var: 1

Không nên sử dụng lệnh @delete@ để xóa 1 biến.

* *_warning_*

<pre><code class="javascript"> 
var x;
delete x;
</code></pre>

#### no&#45;self&#45;assign: 2

Không được gán một biến với chính nó.

* *_incorrect_*

<pre><code class="javascript"> 
foo = foo;
[a, b] = [a, b];
[a, ...b] = [x, ...b];
({a, b} = {a, x});
</code></pre>

#### no&#45;shadow&#45;restricted&#45;names: 2

Không được đặt tên hàm hoặc tên biến trùng với @keyword@.

* *_incorrect_*

<pre><code class="javascript">
function NaN(){}

!function(Infinity){};

var undefined;

try {} catch(eval){}
</code></pre>

#### no&#45;shadow: 2

Không được đặt các tên biến ở @local@ trùng với tên các hàm, biến ở @global@

* *_incorrect_*

<pre><code class="javascript">
var a = 3;
function b() {
    var a = 10;
}

var b = function () {
    var a = 10;
}

function b(a) {
    a = 10;
}
b(a);

if (true) {
    let a = 5;
}
</code></pre>

#### no&#45;undef&#45;init: 1

Không cần thiết phải gán giá trị lúc khởi tạo cho biến là @undifined@

* *_warning_*

<pre><code class="javascript"> 
var foo = undefined;
let bar = undefined;
</code></pre>

#### no&#45;undefined: 2

Không được đặt tên biến là @undefined@.

Nếu muốn kiểm tra kiểu của biến là @undefined@ thì nên sử dụng @typeof@.

Sử dụng @void@ để khởi tạo giá trị cho @undefined@ nếu cần thiết.

* *_incorrect_*

<pre><code class="javascript">
var foo = undefined;

var undefined = 'foo';

if (foo === undefined) {
    // ...
}

function foo(undefined) {
    // ...
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
var foo = void 0;

var Undefined = 'foo';

if (typeof foo === 'undefined') {
    // ...
}

global.undefined = 'foo';
</code></pre>

#### no&#45;unused&#45;var: 2

Không được tồn tại các biến, hàm, tham số không được dùng đến trong code.

* *_incorrect_*

<pre><code class="javascript">
// It checks variables you have defined as global
some_unused_var = 42;

var x;

// Write-only variables are not considered as used.
var y = 10;
y = 5;

// A read for a modification of itself is not considered as used.
var z = 0;
z = z + 1;

// By default, unused arguments cause warnings.
(function(foo) {
    return 5;
})();

// Unused recursive functions also cause warnings.
function fact(n) {
    if (n &lt; 2) return 1;
    return n * fact(n - 1);
}
</code></pre>

#### no&#45;use&#45;before&#45;define: 2

Không được sử dụng các hàm, biến khi chưa định nghĩa.

* *_incorrect_*

<pre><code class="javascript">
 alert(a);
var a = 10;

f();
function f() {}

function g() {
    return b;
}
var b = 1;

// With blockBindings: true
{
    alert(c);
    let c = 1;
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
var a;
a = 10;
alert(a);

function f() {}
f(1);

var b = 1;
function g() {
    return b;
}

// With blockBindings: true
{
    let C;
    c++;
}
</code></pre>

### 2. Legacy
#### comma&#45;dangle: 2

Không được có dấu phẩy ở giá trị cuối cùng trong các @object@, @array@.

* *_incorrect_*

<pre><code class="javascript">
var foo = {
    bar: 'baz',
    qux: 'quux',
};

var arr = [1,2,];

foo({
  bar: 'baz',
  qux: 'quux',
});
</code></pre>

* *_correct_*

<pre><code class="javascript">
var foo = {
    bar: 'baz',
    qux: 'quux'
};

var arr = [1,2];

foo({
  bar: 'baz',
  qux: 'quux'
});
</code></pre>

#### no&#45;bitwise: 2

Không được sử dụng các phép toán trên bit @bitwise@ như @&@, @|@, @<<@, @>>@. Nên thay bằng @&&@, @||@, @<@, @>@.

* *_incorrect_*

<pre><code class="javascript">
var x = y | z;

var x = y & z;

var x = y ^ z;

var x = ~ z;

var x = y << z;

var x = y >> z;

var x = y >>> z;

x |= y;

x &= y;

x ^= y;

x <<= y;

x >>= y;

x >>>= y;
</code></pre>

* *_correct_*

<pre><code class="javascript">
var x = y || z;

var x = y && z;

var x = y > z;

var x = y < z;

x += y;
</code></pre>

### 3. Errors
#### no&#45;cond&#45;assign: 2

Không được sử dụng các điều kiện không rõ ràng trong các cấu trúc @if@, @for@, @while@, @do...while@.
&#42; *_incorrect_*

<pre><code class="javascript">
// Unintentional assignment
var x;
if (x = 0) {
    var b = 1;
}

// Practical example that is similar to an error
function setHeight(someNode) {
    'use strict';
    do {
        someNode.height = '100px';
    } while (someNode = someNode.parentNode);
}
</code></pre>

* *_incorrect_*

<pre><code class="javascript">
// Assignment replaced by comparison
var x;
if (x === 0) {
    var b = 1;
}

// Practical example that wraps the assignment in parentheses
function setHeight(someNode) {
    'use strict';
    do {
        someNode.height = '100px';
    } while ((someNode = someNode.parentNode));
}

// Practical example that wraps the assignment and tests for 'null'
function setHeight(someNode) {
    'use strict';
    do {
        someNode.height = '100px';
    } while ((someNode = someNode.parentNode) !== null);
}
</code></pre>

#### no&#45;console: 2

Không được sử dụng hàm @console@.
&#42; *_incorrect_*

<pre><code class="javascript"> console.log('Log a debug level message.');
console.warn('Log a warn level message.');
console.error('Log an error level message.');
</code></pre>

#### no&#45;constant&#45;condition: 2

Không được sử dụng các biểu thức @constant@ lúc kiểm tra điều kiện của các cấu trúc @if@, @for@, @while@, @do..while@.
&#42; *_incorrect_*

<pre><code class="javascript">
if (false) {
    doSomethingUnfinished();
}

if (void x) {
    doSomethingUnfinished();
}

for (;-2;) {
    doSomethingForever();
}

while (typeof x) {
    doSomethingForever();
}

do {
    doSomethingForever();
} while (x = -1);

var result = 0 ? a : b;
</code></pre>

* *_incorrect_*

<pre><code class="javascript">
if (x === 0) {
    doSomething();
}

for (;;) {
    doSomethingForever();
}

while (typeof x === 'undefined') {
    doSomething();
}

do {
    doSomething();
} while (x);

var result = x !== 0 ? a : b;
</code></pre>

#### no&#45;debugger: 2

Không được sử dụng hàm @debugger@.
&#42; *_incorrect_*

<pre><code class="javascript"> function isTruthy(x) {
    debugger;
    return Boolean(x);
}
</code></pre>

h3(#no-dupe-keys-2). no&#45;dupe&#45;keys: 2

Các key không được lặp lại.

* *_incorrect_*

<pre><code class="javascript">
var foo = {
    bar: 'baz',
    bar: 'qux'
};

var foo = {
    'bar': 'baz',
    bar: 'qux'
};

var foo = {
    0x1: 'baz',
    1: 'qux'
}
</code></pre>

* *_incorrect_*

<pre><code class="javascript"> var foo = {
    bar: 'baz',
    quxx: 'qux'
};
</code></pre>

#### no&#45;duplicate&#45;case: 2

Không được có 2 điều kiện @case@ giống nhau trong một cấu trúc @switch case@.

* *_incorrect_*

<pre><code class="javascript">
var a = 1,
    one = 1;

switch (a) {
    case 1:
        break;
    case 2:
        break;
    case 1:         // duplicate test expression
        break;
    default:
        break;
}

switch (a) {
    case one:
        break;
    case 2:
        break;
    case one:         // duplicate test expression
        break;
    default:
        break;
}

switch (a) {
    case '1':
        break;
    case '2':
        break;
    case '1':         // duplicate test expression
        break;
    default:
        break;
}
</code></pre>

* *_incorrect_*

<pre><code class="javascript">
var a = 1,
    one = 1;

switch (a) {
    case 1:
        break;
    case 2:
        break;
    case 3:
        break;
    default:
        break;
}

switch (a) {
    case one:
        break;
    case 2:
        break;
    case 3:
        break;
    default:
        break;
}

switch (a) {
    case '1':
        break;
    case '2':
        break;
    case '3':
        break;
    default:
        break;
}
</code></pre>

h3(#no-empty-character-class-1). no&#45;empty&#45;character&#45;class: 1

Không được để trống @character classes@ trong @regular expression@.

* *_incorrect_*

<pre><code class="javascript"> /^abc[]/.test('abcdefg'); // false
'abcdefg'.match(/^abc[]/); // null
</code></pre>

* *_incorrect_*

<pre><code class="javascript">
/^abc/.test('abcdefg'); // true
'abcdefg'.match(/^abc/); // ['abc']

/^abc[a-z]/.test('abcdefg'); // true
'abcdefg'.match(/^abc[a-z]/); // ['abcd']
</code></pre>

h3(#no-empty-2). no&#45;empty: 2

Không được có @block@ rỗng. &#42; *_incorrect_*

<pre><code class="javascript">
if (foo) {
}

while (foo) {
}

switch(foo) {
}

try {
    doSomething();
} catch(ex) {

} finally {

}
</code></pre>

* *_incorrect_*

<pre><code class="javascript">
if (foo) {
    // empty
}

while (foo) {
    /* empty */
}

try {
    doSomething();
} catch (ex) {
    // continue regardless of error
}

try {
    doSomething();
} finally {
    /* continue regardless of error */
}
</code></pre>

#### no&#45;ex&#45;assign: 2

Không được gán giá trị cho tham số trong @catch@ clauses. &#42; *_incorrect_*

<pre><code class="javascript"> try {
    // code
} catch (e) {
    e = 10;
}
</code></pre>

* *_incorrect_*

<pre><code class="javascript"> try {
    // code
} catch (e) {
    var foo = 10;
}
</code></pre>

#### no&#45;extra&#45;boolean&#45;cast: 2

Không tử dụng các toán tử boolean không có ý nghĩa hoặc không cần thiết.

* *_incorrect_*

<pre><code class="javascript">
var foo = !!!bar;

var foo = !!bar ? baz : bat;

var foo = Boolean(!!bar);

var foo = new Boolean(!!bar);

if (!!foo) {
    // ...
}

if (Boolean(foo)) {
    // ...
}

while (!!foo) {
    // ...
}

do {
    // ...
} while (Boolean(foo));

for (; !!foo; ) {
    // ...
}
</code></pre>

* *_incorrect_*

<pre><code class="javascript">
var foo = !!bar;
var foo = Boolean(bar);

function foo() {
    return !!bar;
}

var foo = bar ? !!baz : !!bat;
</code></pre>

#### no&#45;extra&#45;semi: 2

Không sử dụng các dấu chấm phấy không cần thiết.

* *_incorrect_*

<pre><code class="javascript"> var x = 5;;
</code></pre>

* *_incorrect_*

<pre><code class="javascript"> var x = 5;
</code></pre>

#### no&#45;func&#45;assign: 2

Không được gán giá trị cho các @function@.
&#42; *_incorrect_*

<pre><code class="javascript">
function foo() {}
foo = bar;

function foo() {
    foo = bar;
}
</code></pre>

* *_incorrect_*

<pre><code class="javascript">
var foo = function () {}
foo = bar;

function foo(foo) { // `foo` is shadowed.
    foo = bar;
}

function foo() {
    var foo = bar;  // `foo` is shadowed.
}
</code></pre>

#### no&#45;inner&#45;declarations: 2

Không nên định nghĩa các @function@ hoặc @variable@ trong @nested block@. &#42; *_warning_*

<pre><code class="javascript">
if (test) {
    function doSomething() { }
}

function doSomethingElse() {
    if (test) {
        function doAnotherThing() { }
    }
}
</code></pre>

* *_incorrect_*

<pre><code class="javascript">
function doSomething() { }

function doSomethingElse() {
    function doAnotherThing() { }
}

if (test) {
    asyncCall(id, function (err, data) { });
}

var fn;
if (test) {
    fn = function fnExpression() { };
}
</code></pre>

#### no&#45;invalid&#45;regexp: 2

Không được sử dụng các regular expression trong RegExp constructors.
&#42; *_incorrect_*

<pre><code class="javascript">
RegExp('[')

RegExp('.', 'z')

new RegExp('\\')
</code></pre>

* *_incorrect_*

<pre><code class="javascript">
RegExp('.')

new RegExp

this.RegExp('[')
</code></pre>

##### no&#45;regex&#45;spaces: 2

Không được cách nhiều hơn 1 @space@ giữa các từ trong @regular expression@. &#42; *_incorrect_*

<pre><code class="javascript"> var re = /foo   bar/;
var re = new RegExp('foo   bar');
</code></pre>

* *_incorrect_*

<pre><code class="javascript"> var re = /foo {3}bar/;
var re = new RegExp('foo {3}bar');
</code></pre>

h3(#no-sparse-arrays-2). no&#45;sparse&#45;arrays: 2

Không được để thừa các dấu phẩy trong mảng.
&#42; *_incorrect_*

<pre><code class="javascript"> var items = [,];
var colors = [ 'red',, 'blue' ];
</code></pre>

* *_incorrect_*

<pre><code class="javascript">
var items = [];
var items = new Array(23);

// trailing comma (after the last element) is not a problem
var colors = [ 'red', 'blue', ];
</code></pre>

#### no&#45;unreachable: 2

Không được viết code ở sau các câu lệnh @return@, @throw@, @continue@, @break@. Vì các code này sẽ không được chạy, dễ gây lỗi.
&#42; *_incorrect_*

<pre><code class="javascript">
function foo() {
    return true;
    console.log('done');
}

function bar() {
    throw new Error('Oops!');
    console.log('done');
}

while(value) {
    break;
    console.log('done');
}

throw new Error('Oops!');
console.log('done');

function baz() {
    if (Math.random() &lt; 0.5) {
        return;
    } else {
        throw new Error();
    }
    console.log('done');
}

for (;;) {}
console.log('done');
</code></pre>

* *_incorrect_*

<pre><code class="javascript">
function foo() {
    return bar();
    function bar() {
        return 1;
    }
}

function bar() {
    return x;
    var x;
}

switch (foo) {
    case 1:
        break;
        var x;
}
</code></pre>

h3(#use-isnan-2). use&#45;isnan: 2

Sử dụng hàm @isNaN@ thay cho @NaN@.
&#42; *_incorrect_*

<pre><code class="javascript">
if (foo == NaN) {
    // ...
}

if (foo != NaN) {
    // ...
}
</code></pre>

* *_incorrect_*

<pre><code class="javascript">
if (isNaN(foo)) {
    // ...
}

if (!isNaN(foo)) {
    // ...
}
</code></pre>

#### valid&#45;typeof

Phải viết đúng tên các kiểu khi sử dụng @typeof@. Chú ý chính tả. &#42; *_incorrect_*

<pre><code class="javascript"> typeof foo === 'strnig'
typeof foo == 'undefimed'
typeof bar != 'nunber'
typeof bar !== 'fucntion'
</code></pre>

* *_incorrect_*

<pre><code class="javascript"> typeof foo === 'string'
typeof bar == 'undefined'
typeof foo === baz
typeof bar === typeof qux
</code></pre>

#### no&#45;unexpected&#45;multiline: 1

Tránh viết các câu lệnh trên nhiều dòng.

*_warning_*

<pre><code class="javascript">
var foo = bar
(1 || 2).baz();

var hello = 'world'
[1, 2, 3].forEach(addNumber);

let x = function() {}
`hello`

let x = function() {}
x
`hello`
</code></pre>

*_correct_*

<pre><code class="javascript">
var foo = bar;
(1 || 2).baz();

var foo = bar
;(1 || 2).baz()

var hello = 'world';
[1, 2, 3].forEach(addNumber);

var hello = 'world'
void [1, 2, 3].forEach(addNumber);

let x = function() {};
`hello`

let tag = function() {}
tag `hello`
</code></pre>

### 4. Styles
#### array&#45;bracket&#45;spacing: 2

Không được có khoảng trắng sau dấu mở ngoặc và trước dấu đóng ngoặc khi khai báo @array@.

* *_incorrect_*

<pre><code class="javascript"> var arr = [ 'foo', 'bar' ];
var arr = ['foo', 'bar' ];
var arr = [ ['foo'], 'bar'];
var arr = [[ 'foo' ], 'bar'];
var arr = [ 'foo',
  'bar'
];
var [ x, y ] = z;
var [ x,y ] = z;
var [ x, ...y ] = z;
var [ ,,x, ] = z;
</code></pre>

* *_correct_*

<pre><code class="javascript">
var arr = [];
var arr = ['foo', 'bar', 'baz'];
var arr = [['foo'], 'bar', 'baz'];
var arr = [
  'foo',
  'bar',
  'baz'
];
var arr = ['foo',
  'bar'
];
var arr = [
  'foo',
  'bar'];

var [x, y] = z;
var [x,y] = z;
var [x, ...y] = z;
var [,,x,] = z;
</code></pre>

h3(#block-spacing-2). block&#45;spacing: 2

Nếu các @block@ chỉ có 1 dòng thì phải có khoảng trắng sau dấu mở ngoặc và trước dấu đóng ngoặc.

* *_incorrect_*

<pre><code class="javascript"> function foo() {return true;}
if (foo) { bar = 0;}
</code></pre>

* *_correct_*

<pre><code class="javascript"> function foo() { return true; }
if (foo) { bar = 0; }
</code></pre>

##### brace&#45;style: [2, '1tbs']

Sử dụng chuẩn @1tbs@ khi viết các @block@.

* *_incorrect_*

<pre><code class="javascript">
function foo()
{
  return true;
}

if (foo)
{
  bar();
}

try
{
  somethingRisky();
} catch(e)
{
  handleError();
}

if (foo) {
  bar();
}
else {
  baz();
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
function foo() {
  return true;
}

if (foo) {
  bar();
}

if (foo) {
  bar();
} else {
  baz();
}

try {
  somethingRisky();
} catch(e) {
  handleError();
}

// when there are no braces, there are no problems
if (foo) bar();
else if (baz) boom();
</code></pre>

#### comma&#45;spacing: 2

Đối với các dấu phẩy ngăn cách các biến, phải có khoảng trắng phía sau nhưng không được có khoảng trắng phía trước.

* *_incorrect_*

<pre><code class="javascript"> var foo = 1 ,bar = 2;
var arr = [1 , 2];
var obj = {'foo': 'bar' ,'baz': 'qur'};
foo(a ,b);
new Foo(a ,b);
function foo(a ,b){}
a ,b
</code></pre>

* *_correct_*

<pre><code class="javascript"> var foo = 1, bar = 2
    , baz = 3;
var arr = [1, 2];
var arr = [1,, 3]
var obj = {'foo': 'bar', 'baz': 'qur'};
foo(a, b);
new Foo(a, b);
function foo(a, b){}
a, b
</code></pre>

#### comma&#45;style: [2, 'last']

Dấu phấy phải được đặt ở cuối dòng trước khi xuống dòng.

* *_incorrect_*

<pre><code class="javascript">
var foo = 1
,
bar = 2;

var foo = 1
  , bar = 2;

var foo = ['apples'
           , 'oranges'];

function bar() {
    return {
        'a': 1
        ,'b:': 2
    };
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
var foo = 1, bar = 2;

var foo = 1,
    bar = 2;

var foo = ['apples',
           'oranges'];

function bar() {
    return {
        'a': 1,
        'b:': 2
    };
}
</code></pre>


#### eol&#45;last: 2

Phải có một dòng trống khi kết thúc file.

#### indent: [2, 4]

Mỗi @ident@ sử dụng 4 @spaces@.

* *_incorrect_*

<pre><code class="javascript"> if (a) {
  b=c;
  function foo(d) {
    e=f;
  }
}
</code></pre>

* *_correct_*

<pre><code class="javascript"> if (a) {
    b=c;
    function foo(d) {
        e=f;
    }
}
</code></pre>




#### keyword&#45;spacing: 2

Phải có khoảng trắng phía sau mỗi @keyword@.
&#42; *_incorrect_*

<pre><code class="javascript"> if(foo) {
    //...
} else if(bar) {
    //...
} else{
    //...
}
</code></pre>

* *_correct_*

<pre><code class="javascript"> if (foo) {
    //...
} else if (bar) {
    //...
} else {
    //...
}
</code></pre>


#### max&#45;len: [2, 120, 4]

Mỗi dòng được phép sử dụng tối đa 120 kí tự.
1 @tab@ bằng 4 @spaces@.

#### max&#45;statements&#45;per&#45;line: [2, { 'max': 1 }]

Mỗi dòng chỉ được phép có 1 câu lệnh.

* *_incorrect_*

<pre><code class="javascript"> var bar; var baz;
if (condition) { bar = 1; }
for (var i = 0; i < length; ++i) { bar = 1; }
switch (discriminant) { default: break; }
function foo() { bar = 1; }
var foo = function foo() { bar = 1; };
(function foo() { bar = 1; })();
</code></pre>

* *_correct_*

<pre><code class="javascript"> var bar, baz;
if (condition) bar = 1;
for (var i = 0; i < length; ++i);
switch (discriminant) { default: }
function foo() { }
var foo = function foo() { };
(function foo() { })();
</code></pre>

#### new&#45;cap: [2, { 'newIsCap': true }]

Tên khởi tạo phải bắt đầu bằng chữ in hoa.

* *_incorrect_*

<pre><code class="javascript"> var friend = new person();
</code></pre>

* *_correct_*

<pre><code class="javascript"> var friend = new Person();
</code></pre>

#### new&#45;parens: 2

Phải có dấu đóng mở ngoặc lúc khởi tạo object.

* *_incorrect_*

<pre><code class="javascript"> var person = new Person;
</code></pre>

* *_correct_*

<pre><code class="javascript"> var person = new Person();
</code></pre>

#### newline&#45;after&#45;var: 2

Phải có dòng trống sau khi khai báo @var@.
&#42; *_incorrect_*

<pre><code class="javascript"> var greet = 'hello,',
    name = 'world';
console.log(greet, name);
</code></pre>

* *_correct_*

<pre><code class="javascript">
var greet = 'hello,',
    name = 'world';

console.log(greet, name);
</code></pre>

#### newline&#45;before&#45;return: 2

Phải có dòng trống trước khi @return@.
&#42; *_incorrect_*

<pre><code class="javascript"> function foo(bar) {
    if (!bar) {
        return;
    }
    return bar;
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
function foo(bar) {
    if (!bar) {
        return;
    }

    return bar;
}  
</code></pre>

#### no&#45;lonely&#45;if: 2

Không được sử dụng cấu trúc @if@ lồng nhau nếu có thể sử dụng @esle if@. &#42;

 * *_incorrect_*

<pre><code class="javascript">
  if (condition) {
    // ...
} else {
    if (anotherCondition) {
        // ...
    }
}

if (condition) {
    // ...
} else {
    if (anotherCondition) {
        // ...
    } else {
        // ...
    }
}
</code></pre>

* *_correct_*  

<pre><code class="javascript">
if (condition) { // ... } else if (anotherCondition) { // ... }

if (condition) { // ... } else if (anotherCondition) { // ... } else { // ... }

if (condition) { // ... } else { if (anotherCondition) { // ... } doSomething(); } 
</code></pre>

#### no&#45;mixed&#45;spaces&#45;and&#45;tabs: 2

Không được dùng cả @space@ và @tab@ cùng lúc để ident.

* *_incorrect_*

<pre><code class="javascript">
  function add(x, y) {
// --->..return x + y;

      return x + y;
}

function main() {
// --->var x = 5,
// --->....y = 7;

    var x = 5,
        y = 7;
}
</code></pre>

* *_correct_*  

<pre><code class="javascript">   function add(x, y) {
// --->return x + y;
return x + y;
}
</code></pre>


#### no&#45;multiple&#45;empty&#45;lines: 1

Không nên để nhiều dòng trống.

h3(#no-nested-ternary-2). no&#45;nested&#45;ternary: 2

Không được sử dụng toán tử 3 ngôi lồng nhau. Nên sử dụng @if else@ để thay thế.

* *_incorrect_*

<pre><code class="javascript">
 var thing = foo ? bar : baz === qux ? quxx : foobar;

foo ? baz === qux ? quxx() : foobar() : bar();
</code></pre>

* *_correct_*  

<pre><code class="javascript"> var thing = foo ? bar : foobar;

var thing;

if (foo) { thing = bar; } else if (baz === qux) { thing = quxx; } else { thing = foobar; } 
</code></pre>

h3(#no-new-object-1). no&#45;new&#45;object: 1

Tránh sử dụng @Object@ constructor.

* *_incorrect_*

<pre><code class="javascript"> var myObject = new Object();
var myObject = new Object;
</code></pre>

* *_correct_*  

<pre><code class="javascript"> var myObject = new CustomObject();
var myObject = {};
</code></pre>


h3(#no-spaced-func-1). no&#45;spaced&#45;func: 1

Không được có khoảng trắng giữa tên hàm và dấu mở ngoặc lúc gọi hàm.

* *_incorrect_*

<pre><code class="javascript"> fn ()
fn
()
</code></pre>

* *_correct_*  

<pre><code class="javascript">   fn()
</code></pre>



#### no&#45;trailing&#45;spaces: 2

Không được có khoẳng trắng khi kết thúc file.

* *_incorrect_*

<pre><code class="javascript"> var foo = 0;//•••••
var baz = 5;//••
//•••••
</code></pre>

* *_correct_*  

<pre><code class="javascript"> var foo = 0;
var baz = 5;
</code></pre>


#### no&#45;underscore&#45;dangle: 1

Tránh sử dụng dấu gạch dưới @_@ lúc định danh.

* *_incorrect_*

<pre><code class="javascript"> var foo_;
var __proto__ = {};
foo._bar();
</code></pre>

* *_correct_*  

<pre><code class="javascript"> var _ = require('underscore');
var obj = _.contains(items, item);
obj.__proto__ = {};
var file = __filename;
</code></pre>


#### no&#45;unneeded&#45;ternary: 1

Tránh sử dụng toán tử 3 ngôi nếu không cần thiết.

* *_incorrect_*

<pre><code class="javascript">
// Bad
var isYes = answer === 1 ? true : false;

// Good
var isYes = answer === 1;


// Bad
var isNo = answer === 1 ? false : true;

// Good
var isNo = answer !== 1;  

// Bad
var foo = bar ? bar : 1;

// Good
var foo = bar || 1;
</code></pre>

#### no&#45;whitespace&#45;before&#45;property: 1

Không nên có các khoảng trước hoặc sau các dấu chấm hay dấu mở đóng ngoặc nếu chúng ở trên cùng một dòng.

* *_incorrect_*

<pre><code class="javascript">
foo [bar]

foo. bar

foo .bar

foo. bar. baz

foo. bar()
  .baz()

foo
  .bar(). baz()
</code></pre>

* *_correct_*  

<pre><code class="javascript"> foo.bar

foo[bar]

foo[ bar ]

foo.bar.baz

foo .bar().baz()

foo .bar() .baz()

foo. bar(). baz() </code></pre>

h3(#object-curly-spacing-2). object&#45;curly&#45;spacing: 2

Không được khoảng trắng sau dấu mở ngoặc hoặc trước dấu đóng ngoặc trong các câu lệnh @import@, @export@, @array@, @object@.

* *_incorrect_*

<pre><code class="javascript"> var obj = { 'foo': 'bar' };
var obj = {'foo': 'bar' };
var obj = { baz: {'foo': 'qux'}, bar};
var obj = {baz: { 'foo': 'qux'}, bar};
var {x } = y;
import { foo } from 'bar';
</code></pre>

* *_correct_*  

<pre><code class="javascript"> var obj = {'foo': 'bar'};
var obj = {'foo': {'bar': 'baz'}, 'qux': 'quxx'};
var obj = {
  'foo': 'bar'
};
var obj = {'foo': 'bar'
};
var obj = {
  'foo':'bar'};
var obj = {};
var {x} = y;
import {foo} from 'bar';
</code></pre>


#### one&#45;var&#45;declaration&#45;per&#45;line: 2

Các biến không được phép khởi tạo trên cùng một dòng trong câu lệnh var. Phải xuống dòng khi khai báo biến mới.

* *_incorrect_*

<pre><code class="javascript"> var a, b;
let a, b = 0;
const a = 0, b = 0;
</code></pre>

* *_correct_*  

<pre><code class="javascript"> var a, b;

let a, b = 0; </code></pre>

#### padded&#45;blocks: 1

Không nên có dòng trắng trong các block.

* *_incorrect_*

<pre><code class="javascript">
if (a) {

    b();

}

if (a)
{

    b();

}

if (a) {

    // comment
    b();

}
</code></pre>

* *_correct_*

<pre><code class="javascript">
if (a) {
    b();
}

if (a) { b(); }

if (a)
{
    b();
}

if (a) {

    b();
}
</code></pre>

#### quote&#45;props: 2

Phải có nháy kép khi khai báo @property@.

* *_incorrect_*

<pre><code class="javascript"> var object1 = {
    property: true
};
</code></pre>


* *_correct_*  

<pre><code class="javascript"> var object2 = {
'property': true
};
</code></pre>


#### semi&#45;spacing: 2

Phải có khoảng trắng phía sau dấu @;@ nhưng không được có khoảng trắng ở phía trước. &#42; 

* *_incorrect_*

<pre><code class="javascript"> var foo ;
var foo;var bar;
throw new Error('error') ;
while (a) { break ; }
for (i = 0 ; i < 10 ; i++) {}
for (i = 0;i < 10;i++) {}
</code></pre>

* *_correct_*

<pre><code class="javascript"> var foo;
var foo; var bar;
throw new Error('error');
while (a) { break; }
for (i = 0; i < 10; i++) {}
for (;;) {}
if (true) {;}
;foo();
</code></pre>

#### semi: 2

Bắt buộc phải có dấu @;@ cuối mỗi câu lệnh.
&#42; *_incorrect_*

<pre><code class="javascript">
 var name = 'ESLint'

object.method = function() {
    // ...
}
</code></pre>

* *_correct_*  

<pre><code class="javascript"> var name = 'ESLint';

object.method = function() { // ... }; </code></pre>

#### space&#45;before&#45;blocks: 2

Luôn phải có khoảng trắng trước mỗi @block@. &#42; 

* *_incorrect_*

<pre><code class="javascript">
  if (a){
    b();
}

function a(){}

for (;;){
    b();
}

try{} catch(a){}

class Foo{
  constructor(){}
}
</code></pre>

* *_correct_*  

<pre><code class="javascript"> if (a) { b(); }

function a() {}

for (;;) { b(); }

try {} catch(a) {}

</code></pre>
  


#### space&#45;in&#45;parens: 2

Không được có khoảng trắng phía trước dấu đóng ngoặc và phía sau dấu mở ngoặc.

* *_incorrect_*

<pre><code class="javascript">
foo( 'bar');
foo('bar' );
foo( 'bar' );

var foo = ( 1 + 2 ) * 3;
( function () { return 'bar'; }() );
</code></pre>

* *_correct_*  

<pre><code class="javascript"> foo();
foo('bar');
var foo = (1 + 2) * 3;
(function () { return 'bar'; }());
</code></pre>


#### space&#45;infix&#45;ops: 2

Phải có khoảng trắng giữa các toán hạng và các toán tử.

* *_incorrect_*

<pre><code class="javascript">
a+b

a+ b

a +b

a?b:c

const a={b:1};

var {a=0}=bar;

function foo(a=0) { }
</code></pre>

* *_correct_*  

<pre><code class="javascript">  a + b

a       + b

a ? b : c

const a = {b:1};

var {a = 0} = bar;

function foo(a = 0) { } </code></pre>


#### wrap&#45;regex

Phải có dấu @(@ @)@ để ngăn cách regular expression với các thành phần khác.

* *_incorrect_*

<pre><code class="javascript">  function a() {
    return /foo/.test('bar');
}
</code></pre>

* *_correct_*  

<pre><code class="javascript">  function a() {
return (/foo/).test('bar');
}
</code></pre>


### 5. Best-Practices

#### array&#45;callback&#45;return: 2

Phải có @return@ ở callback khi sử dụng các hàm của @Array@.

Chú ý các hàm sau: 
&#45; Array.from 
&#45; Array.prototype.filter 
&#45; Array.prototype.findIndex
&#45; Array.prototype.map
&#45; Array.prototype.reduce
&#45; Array.prototype.reduceRight
&#45; Array.prototype.some
&#45; Array.prototype.sort

* *_incorrect_*

<pre><code class="javascript">
var indexMap = myArray.reduce(function(memo, item, index) {
    memo[item] = index;
}, {});

var foo = Array.from(nodes, function(node) {
    if (node.tagName === 'DIV') {
        return true;
    }
});

var bar = foo.filter(function(x) {
    if (x) {
        return true;
    } else {
        return;
    }
});
</code></pre>

* *_correct_*

<pre><code class="javascript">
var indexMap = myArray.reduce(function(memo, item, index) {
    memo[item] = index;
    return memo;
}, {});

var foo = Array.from(nodes, function(node) {
    if (node.tagName === 'DIV') {
        return true;
    }
    return false;
});

var bar = foo.map(node => node.getAttribute('id'));
</code></pre>

#### consistent&#45;return: 2

Gía trị sau hàm @return@ phải rõ ràng và nên cùng kiểu với @return@ khác ở cùng @block@.

* *_incorrect_*

<pre><code class="javascript">
function doSomething(condition) {
    if (condition) {
        return true;
    } else {
        return;
    }
}

function doSomething(condition) {
    if (condition) {
        return true;
    }
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
function doSomething(condition) {
    if (condition) {
        return true;
    } else {
        return false;
    }
}

function Foo() {
    if (!(this instanceof Foo)) {
        return new Foo();
    }

    this.a = 0;
}
</code></pre>

#### curly: 2

Phải có mở đóng ngoặc ở các cấu trúc @if else@, @while do@ dù chỉ có một dòng.

* *_incorrect_*

<pre><code class="javascript">
if (foo) foo++;

while (bar)
    baz();

if (foo) {
    baz();
} else qux();
</code></pre>

* *_correct_*

<pre><code class="javascript">
if (foo) {
    foo++;
}

while (bar) {
    baz();
}

if (foo) {
    baz();
} else {
    qux();
}
</code></pre>

#### default&#45;case: 2

Bắt buộc phải có @default@ trong cấu trúc @swtich case@.

* *_incorrect_*

<pre><code class="javascript"> switch (a) {
    case 1:
        /* code */
        break;
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
switch (a) {
    case 1:
        /* code */
        break;

    default:
        /* code */
        break;
}

</code></pre>

#### dot&#45;location: 2

Phải xuống dòng rồi mới sử dụng dấu @.@ trong trường hợp câu lệnh qúa dài.

* *_incorrect_*

<pre><code class="javascript"> var foo = object.
property;
</code></pre>

* *_correct_*

<pre><code class="javascript"> var foo = object
.property;
var bar = object.property;
</code></pre>

#### guard&#45;for&#45;in: 1

Nên có @if else@ để lọc điều kiện trong cấu trúc @for in@ .

* *_warning_*

<pre><code class="javascript"> for (key in foo) {
    doSomething(key);
}
</code></pre>

* *_correct_*

<pre><code class="javascript"> for (key in foo) {
    if ({}.hasOwnProperty.call(foo, key)) {
        doSomething(key);
    }
}
</code></pre>

#### no&#45;caller: 1

Không nên sử dụng hàm @caller@ hoặc @callee@.

* *_incorrect_*

<pre><code class="javascript">
function foo(n) {
    if (n <= 0) {
        return;
    }

    arguments.callee(n - 1);
}

[1,2,3,4,5].map(function(n) {
    return !(n > 1) ? 1 : arguments.callee(n - 1) * n;
});
</code></pre>

* *_correct_*

<pre><code class="javascript">
function foo(n) {
    if (n <= 0) {
        return;
    }

    foo(n - 1);
}

[1,2,3,4,5].map(function factorial(n) {
    return !(n > 1) ? 1 : factorial(n - 1) * n;
});
</code></pre>

#### no&#45;div&#45;regex: 2

Phải có @\@ ở các kí tự đặc biệt trong @regular expression@.

* *_incorrect_*

<pre><code class="javascript"> function bar() { return /=foo/; }
</code></pre>

* *_correct_*

<pre><code class="javascript"> function bar() { return /\=foo/; }
</code></pre>

#### no&#45;else&#45;return: 1

Nếu một block @if else@ có @return@, phần @return@ trong else nếu không cần thiết có thể để ra ngoài block.

* *_warning_*

<pre><code class="javascript"> function foo() {
    if (x) {
        return y;
    } else {
        return z;
    }
}
</code></pre>

* *_correct_*  

<pre><code class="javascript">
function foo() {
    if (x) {
        return y;
    }

    return z;
}
</code></pre>

#### no&#45;empty&#45;function: 1

Không nên có các funtion rỗng. Nếu có thì nên có comment rõ ràng.

* *_warning_*

<pre><code class="javascript">
function foo() {}

var foo = function() {};

var foo = () => {};

function* foo() {}

var foo = function*() {};

var obj = {
    foo: function() {},

    foo: function*() {},

    foo() {},

    *foo() {},

    get foo() {},

    set foo(value) {}
};

class A {
    constructor() {}

    foo() {}

    *foo() {}

    get foo() {}

    set foo(value) {}

    static foo() {}

    static *foo() {}

    static get foo() {}

    static set foo(value) {}
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
function foo() {
    // do nothing.
}

var foo = function() {
    // any clear comments.
};

var foo = () => {
    bar();
};

function* foo() {
    // do nothing.
}

var foo = function*() {
    // do nothing.
};

var obj = {
    foo: function() {
        // do nothing.
    },

    foo: function*() {
        // do nothing.
    },

    foo() {
        // do nothing.
    },

    *foo() {
        // do nothing.
    },

    get foo() {
        // do nothing.
    },

    set foo(value) {
        // do nothing.
    }
};

class A {
    constructor() {
        // do nothing.
    }

    foo() {
        // do nothing.
    }

    *foo() {
        // do nothing.
    }

    get foo() {
        // do nothing.
    }

    set foo(value) {
        // do nothing.
    }

    static foo() {
        // do nothing.
    }

    static *foo() {
        // do nothing.
    }

    static get foo() {
        // do nothing.
    }

    static set foo(value) {
        // do nothing.
    }
}
</code></pre>

#### no&#45;empty&#45;pattern: 2

Không được có các pattern rỗng.

* *_incorrect_*

<pre><code class="javascript"> var {} = foo;
var [] = foo;
var {a: {}} = foo;
var {a: []} = foo;
function foo({}) {}
function foo([]) {}
function foo({a: {}}) {}
function foo({a: []}) {}
</code></pre>

* *_correct_*

<pre><code class="javascript"> var {a = {}} = foo;
var {a = []} = foo;
function foo({a = {}}) {}
function foo({a = []}) {}
</code></pre>

#### no&#45;extra&#45;label: 1

Không nên có các label không cần thiết.

* *_warning_*

<pre><code class="javascript">
A: while (a) {
    break A;
}

B: for (let i = 0; i < 10; ++i) {
    break B;
}

C: switch (a) {
    case 0:
        break C;
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
while (a) {
    break;
}

for (let i = 0; i < 10; ++i) {
    break;
}

switch (a) {
    case 0:
        break;
}

A: {
    break A;
}

B: while (a) {
    while (b) {
        break B;
    }
}

C: switch (a) {
    case 0:
        while (b) {
            break C;
        }
        break;
}
</code></pre>

#### no&#45;eval: 2

Không được sử dụng hàm @eval@.

* *_incorrect_*

<pre><code class="javascript">
var obj = { x: 'foo' },
    key = 'x',
    value = eval('obj.' + key);

(0, eval)('var a = 0');

var foo = eval;
foo('var a = 0');

// This `this` is the global object.
this.eval('var a = 0');
</code></pre>

* *_correct_*

<pre><code class="javascript">
var obj = { x: 'foo' },
    key = 'x',
    value = obj[key];

class A {
    foo() {
        // This is a user-defined method.
        this.eval('var a = 0');
    }

    eval() {
    }
}
</code></pre>

#### no&#45;extend&#45;native: 1

Không nên modify prototype được tạo trong các @object@. &#45; *_incorrect_*

<pre><code class="javascript"> Object.prototype.a = 'a';
Object.defineProperty(Array.prototype, 'times', { value: 999 });
</code></pre>

* *_correct_*

<pre><code class="javascript"> Object.prototype.a = 'a';
</code></pre>

#### no&#45;extra&#45;bind: 1

Không nên sử dụng method bind() trong trường hợp không cần thiết.

* *_warning_*

<pre><code class="javascript">
var x = function () {
    foo();
}.bind(bar);

var x = (() => {
    foo();
}).bind(bar);

var x = (() => {
    this.foo();
}).bind(bar);

var x = function () {
    (function () {
      this.foo();
    }());
}.bind(bar);

var x = function () {
    function foo() {
      this.bar();
    }
}.bind(baz);
</code></pre>

* *_correct_*

<pre><code class="javascript">
var x = function () {
    this.foo();
}.bind(bar);

var x = function (a) {
    return a + 1;
}.bind(foo, bar);
</code></pre>

#### no&#45;fallthrough: 1

Cần có @break@, @return@, @throw@ trong cấu trúc @switch case@. Nếu không có thì phải comment rõ ràng.

* *_incorrect_*

<pre><code class="javascript">
switch(foo) {
    case 1:
        doSomething();

    case 2:
        doSomething();
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
switch(foo) {
    case 1:
        doSomething();
        break;

    case 2:
        doSomething();
}

function bar(foo) {
    switch(foo) {
        case 1:
            doSomething();
            return;

        case 2:
            doSomething();
    }
}

switch(foo) {
    case 1:
        doSomething();
        throw new Error('Boo!');

    case 2:
        doSomething();
}

switch(foo) {
    case 1:
    case 2:
        doSomething();
}

switch(foo) {
    case 1:
        doSomething();
        // falls through

    case 2:
        doSomething();
}
</code></pre>

#### no&#45;floating&#45;decimal: 2

Phải viết rõ ràng các số kiểu @float@.

* *_incorrect_*

<pre><code class="javascript"> var num = .5;
var num = 2.;
var num = -.7;
</code></pre>

* *_correct_*

<pre><code class="javascript"> var num = 0.5;
var num = 2.0;
var num = -0.7;
</code></pre>

#### no&#45;implied&#45;eval: 2

Vì trong javascript có thể impliment @eval()@ qua các hàm @setTimeout()@, @setInterval()@ hoặc @execScript()@ nên khi sử dụng các hàm này phải chú ý.

* *_incorrect_*

<pre><code class="javascript">
setTimeout('alert('Hi!');', 100);

setInterval('alert('Hi!');', 100);

execScript('alert('Hi!')');

window.setTimeout('count = 5', 10);

window.setInterval('foo = bar', 10);
</code></pre>

* *_correct_*

<pre><code class="javascript">
setTimeout(function() {
    alert('Hi!');
}, 100);

setInterval(function() {
    alert('Hi!');
}, 100);
</code></pre>

#### no&#45;invalid&#45;this: 1

Không sử dụng @this@ không hợp lệ. Tham khảo "tại đây":http://eslint.org/docs/rules/no-invalid-this

h3(#no-iterator-1). no&#45;iterator: 1

Không nên sử dụng @__iterator__@ property.

* *_warning_*

<pre><code class="javascript">
Foo.prototype.__iterator__ = function() {
    return new FooIterator(this);
};

foo.__iterator__ = function () {};

foo['__iterator__'] = function () {};

</code></pre>

* *_correct_*

<pre><code class="javascript"> var __iterator__ = foo; // Not using the `__iterator__` property.
</code></pre>

#### no&#45;lone&#45;blocks: 2

Không được sử dụng @nested block@.

* *_incorrect_*

<pre><code class="javascript">
{}

if (foo) {
    bar();
    {
        baz();
    }
}

function bar() {
    {
        baz();
    }
}

{
    function foo() {}
}

{
    aLabel: {
    }
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
while (foo) {
    bar();
}

if (foo) {
    if (bar) {
        baz();
    }
}

function bar() {
    baz();
}

{
    let x = 1;
}

{
    const y = 1;
}

{
    class Foo {}
}

aLabel: {
}
</code></pre>

#### no&#45;loop&#45;func: 1

Không nên viết @function@ trong các vòng lặp.

* *_warning_*

<pre><code class="javascript">
for (var i=10; i; i--) {
    (function() { return i; })();
}

while(i) {
    var a = function() { return i; };
    a();
}

do {
    function a() { return i; };
    a();
} while (i);

let foo = 0;
for (let i=10; i; i--) {
    // Bad, function is referencing block scoped variable in the outer scope.
    var a = function() { return foo; };
    a();
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
var a = function() {};

for (var i=10; i; i--) {
    a();
}

for (var i=10; i; i--) {
    var a = function() {}; // OK, no references to variables in the outer scopes.
    a();
}

for (let i=10; i; i--) {
    var a = function() { return i; }; // OK, all references are referring to block scoped variables in the loop.
    a();
}

var foo = 100;
for (let i=10; i; i--) {
    var a = function() { return foo; }; // OK, all references are referring to never modified variables.
    a();
}
//... no modifications of foo after this loop ...
</code></pre>

#### no&#45;magic&#45;numbers: 2

Không được sử dụng @magic number@.

* *_incorrect_*

<pre><code class="javascript"> var dutyFreePrice = 100,
    finalPrice = dutyFreePrice + (dutyFreePrice * 0.25);
</code></pre>

* *_correct_*

<pre><code class="javascript">
var TAX = 0.25;

var dutyFreePrice = 100,
    finalPrice = dutyFreePrice + (dutyFreePrice * TAX);
</code></pre>

#### no&#45;multi&#45;spaces: 2

Không được có nhiều hơn 1 @space@ gi ữa các kí tự.

* *_incorrect_*

<pre><code class="javascript">
var a =  1;

if(foo   === 'bar') {}

a <<  b

var arr = [1,  2];

a ?  b: c
</code></pre>

* *_correct_*

<pre><code class="javascript">
var a = 1;

if(foo === 'bar') {}

a << b

var arr = [1, 2];

a ? b: c
</code></pre>

h3(#no-multi-str-2). no&#45;multi&#45;str: 2

Không được có @multiline string@. Việc này thường xảy ra khi có kí tự @\@ trước khi xuống dòng.

* *_incorrect_*

<pre><code class="javascript"> var x = 'Line 1 \
         Line 2';
</code></pre>

* *_correct_*

<pre><code class="javascript"> var x = 'Line 1\n' +
        'Line 2';
</code></pre>




#### no&#45;new: 2

Lúc khởi tạo object bằng new cần phải được định nghĩa biến rõ ràng.

* *_incorrect_*

<pre><code class="javascript"> new Thing();
</code></pre>

* *_correct_*

<pre><code class="javascript">
var thing = new Thing();

Thing();
</code></pre>

#### no&#45;new&#45;func: 1

Không nên sử dụng new khi khai báo function.

* *_incorrect_*

<pre><code class="javascript"> var x = new Function('a', 'b', 'return a + b');
var x = Function('a', 'b', 'return a + b');
</code></pre>

* *_correct_*

<pre><code class="javascript"> var x = function (a, b) {
    return a + b;
};
</code></pre>

#### no&#45;new&#45;wrappers: 1

Không nên sử dụng @new@ khi khởi tạo @String@, @Number@, @Boolean@.

* *_incorrect_*

<pre><code class="javascript">
var stringObject = new String('Hello world');
var numberObject = new Number(33);
var booleanObject = new Boolean(false);

var stringObject = new String;
var numberObject = new Number;
var booleanObject = new Boolean;
</code></pre>

* *_correct_*

<pre><code class="javascript">
var text = String(someValue);
var num = Number(someValue);

var object = new MyString();
</code></pre>

#### no&#45;octal: 2

Không được sử dụng hệ bát phân.

* *_incorrect_*

<pre><code class="javascript"> var num = 071;
var result = 5 + 07;
</code></pre>

* *_correct_*

<pre><code class="javascript"> var num  = '071';
</code></pre>

#### no&#45;octal&#45;escape: 1

Không được sử dụng kí tự thoát (escape sequence) là hệ bát phân.

* *_incorrect_*

<pre><code class="javascript"> var foo = 'Copyright \251';
</code></pre>

* *_correct_*

<pre><code class="javascript">
var foo = 'Copyright \u00A9';   // unicode

var foo = 'Copyright \xA9';     // hexadecimal
</code></pre>

#### no&#45;redeclare: 1

Không được khởi tạo lại một biến đã được khởi tạo trước đó trong cùng 1 scope.

* *_incorrect_*

<pre><code class="javascript"> var a = 3;
var a = 10;
</code></pre>

* *_correct_*

<pre><code class="javascript"> var a = 3;
// ...
a = 10;
</code></pre>

#### no&#45;return&#45;assign: 2

Không gán gía trị lúc @return@.

* *_incorrect_*

<pre><code class="javascript">
function doSomething() {
    return foo = bar + 2;
}

function doSomething() {
    return foo += 2;
}

function doSomething() {
    return (foo = bar + 2);
</code></pre>

* *_correct_*

<pre><code class="javascript">
function doSomething() {
    return foo == bar + 2;
}

function doSomething() {
    return foo === bar + 2;
}
</code></pre>

#### no&#45;script&#45;url: 2

Không được sử dụng @script url@ kiểu @javascript:@

* *_incorrect_*

<pre><code class="javascript"> location.href = 'javascript:void(0)';
</code></pre>

h3(#no-self-compare-2). no&#45;self&#45;compare: 2

Không được tự so sánh một biến với chính nó.

* *_incorrect_*

<pre><code class="javascript"> var x = 10;
if (x === x) {
    x = 20;
}
</code></pre>

#### no&#45;sequences: 1

Không sử dụng dấu phấy như một toán tử. Nếu là @expression sequence@ thì phải có đóng mở ngoặc.
Tham khảo "tại đây":http://eslint.org/docs/rules/no-sequences

* *_incorrect_*

<pre><code class="javascript">
foo = doSomething(), val;

0, eval('doSomething();');

do {} while (doSomething(), !!test);

for (; doSomething(), !!test; );

if (doSomething(), !!test);

switch (val = foo(), val) {}

while (val = foo(), val < 42);

with (doSomething(), val) {}
</code></pre>

* *_correct_*

<pre><code class="javascript">
foo = (doSomething(), val);

(0, eval)('doSomething();');

do {} while ((doSomething(), !!test));

for (i = 0, j = 10; i < j; i++, j--);

if ((doSomething(), !!test));

switch ((val = foo(), val)) {}

while ((val = foo(), val < 42));

// with ((doSomething(), val)) {}
</code></pre>


#### no&#45;unsafe&#45;finally: 2

Không được có @return@, @throw@, @break@, @continue@ trong @finally@.

* *_incorrect_*

<pre><code class="javascript">
let foo = function() {
    try {
        return 1;
    } catch(err) {
        return 2;
    } finally {
        return 3;
    }
};

let foo = function() {
    try {
        return 1;
    } catch(err) {
        return 2;
    } finally {
        throw new Error;
    }
};
</code></pre>

* *_correct_*

<pre><code class="javascript">
let foo = function() {
    try {
        return 1;
    } catch(err) {
        return 2;
    } finally {
        console.log('hola!');
    }
};

let foo = function() {
    try {
        return 1;
    } catch(err) {
        return 2;
    } finally {
        let a = function() {
            return 'hola!';
        }
    }
};
</code></pre>

#### no&#45;unused&#45;expressions: 2

Không được có các biểu thức không được sử dụng. Tham khảo "tại đây":http://eslint.org/docs/rules/no-unused-expressions.

h3(#no-unused-labels-1). no&#45;unused&#45;labels: 1

Không nên có các @label@ không được sử dụng.

* *_incorrect_*

<pre><code class="javascript">
A: var foo = 0;

B: {
    foo();
}

C:
for (let i = 0; i < 10; ++i) {
    foo();
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
A: {
    if (foo()) {
        break A;
    }
    bar();
}

B:
for (let i = 0; i < 10; ++i) {
    if (foo()) {
        break B;
    }
    bar();
}
</code></pre>

#### no&#45;useless&#45;concat: 2

Không được có các phép toán qúa đơn gianr, không mang nhiều ý nghĩa.

* *_incorrect_*

<pre><code class="javascript"> var a = `some` + `string`;
var a = '1' + '0';
var a = '1' + `0`;
var a = `1` + '0';
var a = `1` + `0`;
</code></pre>

* *_correct_*

<pre><code class="javascript"> var c = a + b;
var c = '1' + a;
var a = 1 + '1';
var c = 1 - 2;
// when the string concatenation is multiline
var c = 'foo' +
    'bar';
</code></pre>

#### no&#45;with: 1

Không nên sử dụng cấu trúc @with@.

* *_warning_*

<pre><code class="javascript"> with (point) {
    r = Math.sqrt(x * x + y * y); // is r a member of point?
}
</code></pre>

* *_correct_*

<pre><code class="javascript"> const r = ({x, y}) => Math.sqrt(x * x + y * y);
</code></pre>

#### radix: 1

Phải chú ý cơ số khi ép kiểu.

* *_warning_*

<pre><code class="javascript">
var num = parseInt('071');

var num = parseInt(someValue);

var num = parseInt('071', 'abc');

var num = parseInt();
</code></pre>

* *_correct_*

<pre><code class="javascript">
var num = parseInt('071', 10);

var num = parseInt('071', 8);

var num = parseFloat(someValue);
</code></pre>

h3(#wrap-iife-2). wrap&#45;iife: 2

Biểu thức function phải có đóng mở ngoặc.

* *_incorrect_*

<pre><code class="javascript"> var x = function () { return { y: 1 };}(); // unwrapped
var x = (function () { return { y: 1 };}()); // wrapped call expression
</code></pre>

* *_correct_*

<pre><code class="javascript"> var x = (function () { return { y: 1 };})(); // wrapped function expression
</code></pre>

#### yoda: 2

Trong biểu thức so sánh, biến phải được đặt phía trước các gía trị.

* *_incorrect_*

<pre><code class="javascript">
if ('red' === color) {
    // ...
}

if (true == flag) {
    // ...
}

if (5 > count) {
    // ...
}

if (-1 < str.indexOf(substr)) {
    // ...
}

if (0 <= x && x < 1) {
    // ...
}
</code></pre>

* *_correct_*

<pre><code class="javascript">
if (5 & value) {
    // ...
}

if (value === 'red') {
    // ...
}
</code></pre>
