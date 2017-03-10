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

### 3. Errors

### 4. Styles

### 5. Best-Practices