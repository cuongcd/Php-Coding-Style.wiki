Welcome to the Php-Coding-Style wiki!


Bộ quy tắc này dựa trên và mở rộng từ "PSR&#45;1":http://www.php-fig.org/psr/psr-1/, basic coding standard

h2(#mục-lục). Mục lục

"Khái quát":http://bts.vn.monipla.com/projects/monipla/wiki/PHP#khai-quat
"Namespace và Use":http://bts.vn.monipla.com/projects/monipla/wiki/PHP#khai-báo-namespace-và-use
"Classes, Properties, Methods":http://bts.vn.monipla.com/projects/monipla/wiki/PHP#classes-properties-và-methods
"Control Structures":http://bts.vn.monipla.com/projects/monipla/wiki/PHP#control-structures
"Closures":http://bts.vn.monipla.com/projects/monipla/wiki/PHP#closures
"Một số quy tắc khác":http://bts.vn.monipla.com/projects/monipla/wiki/PHP#một-số-quy-tắc-khác

h2(#khai-quat). 1. Khái quát

h3(#basic-coding-standard). 1.1 Basic Coding Standard

Code phải tuân theo &quot;coding style guide&quot; "PSR&#45;1":http://www.php-fig.org/psr/psr-1/.

h3(#files). 1.2 Files

Mọi PHP files phải dùng Unix LF (linefeed) line ending.

Mọi PHP files phải kết thúc bằng một dòng trống.

Trong một file chỉ bao gồm code PHP thì không được viết tag đóng @?>@.

h3(#lines). 1.3. Lines

Không có hard limit về độ dài của một dòng.

Soft limit của độ dài một dòng phải là 120 chữ.

Một dòng nên có không quá 80 chữ. Dòng mà dài quá 80 chữ thì nên chia nhỏ ra thành nhiều dòng với độ dài mỗi dòng không quá 80 chữ.

Một dòng không trống không được phép có trailing whitespace (dấu cách ở cuối dòng)

Dòng trống có thể được thêm vào để code có thể được dễ đọc hơn và để phân cách những đoạn code.

Không được phép có quá một statement trên một dòng.

h3(#canh-lề---indenting). 1.4. Canh lề &#45; Indenting

Code không dùng tab, mà phải sử dụng 4 dấu cách làm indent. Chú ý, không nên sửa theo chuẩn này đối với những file cũ của người khác code.

h3(#keywords-và-truefalsenull). 1.5. Keywords và True/False/Null

Những "keywords":http://php.net/manual/en/reserved.keywords.php của PHP phải được viết thường. (không viết hoa)

Những constants của PHP là @true@, @false@, và @null@ cũng cần phải viết thường.

h2(#khai-báo-namespace-và-use). 2. Khai báo Namespace và Use

Cần phải có một dòng trắng phía sau khai báo @namespace@.

Những phần khai báo @use@ phải được đặt phía sau phần khai báo @namespace@.

Phải dùng một từ @use@ cho mỗi khao báo.

Phải có một dòng trắng phía sau đoạn code @use@.

Ví dụ:

<pre><code class="php">

namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

// ... additional PHP code ...

</code></pre>

h2(#classes-properties-và-methods). 3. Classes, Properties, và Methods

Dấu mở ngoặc phải được viết cùng dòng với phần khai báo. Dấu đóng ngoặc phải được viết ở dòng sau của phần body.

h3(#extends-và-implements). 3.1. Extends và Implements

Từ khoá @extends@ và @implements@ phải được viết cùng dòng với tên class.

<pre><code class="php">
namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

class ClassName extends ParentClass implements \ArrayAccess, \Countable {
    // constants, properties, methods
}
</code></pre>

Danh sách những interface được @implements@ có thể được viết trên nhiều dòng, trong đó mỗi dòng theo sau được indent 1 lần. Khi thực hiện việc đó thì tên interface đầu tiên phải được đặt trên 1 dòng mới, và mỗi dòng chỉ được phép chứa tên 1 interface.

<pre><code class="php">

namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

class ClassName extends ParentClass implements
    \ArrayAccess,
    \Countable,
    \Serializable
{
    // constants, properties, methods
}
</code></pre>

h3(#properties). 3.2. Properties

Tính Visibility phải được khai báo ở mọi properties.

Không được dùng từ khoá @var@ để khai báo một property.

Trong một câu thì không được khai báo quá một property.

Tên property không nên được prefix bởi dấu gạch dưới @_@ để biểu thị tính protected hay private.

Khai báo property giống như sau.

<pre><code class="php">

namespace Vendor\Package;

class ClassName {
    public $foo = null;
}
</code></pre>

h3(#methods). 3.3. Methods

Tên Method phải được viết dưới dạng @camelCase@. Tham khảo cách viết camelCase tại "camelCase":https://en.wikipedia.org/wiki/CamelCase.

Tên Method không nên được prefix bởi dấu gạch dưới @_@ để biểu thị tính protected hay private.

Khi khai báo tên method thì không được để một khoảng trắng ở phía sau tên method. Không được có khoảng trắng sau dấu mở ngoặc tròn, và không được có khoảng trắng phía trước dấu đóng ngoặc tròn.

Khai báo một hàm giống như sau. Chú ý đến vị trí của dấu ngặc đơn, dấu phẩy, khoảng trắng và dấu ngoặc nhọn.

<pre><code class="php">

namespace Vendor\Package;

class ClassName {
    public function fooBarBaz($arg1, &amp;$arg2, $arg3 = []) {
        // method body
    }
}
</code></pre>

h3(#method-arguments). 3.4. Method Arguments

Trong danh sách argument (đối số) thì không được có khoảng trắng trước mỗi dấu phẩy, và phải có một khoảng trắng sau mỗi dấu phẩy.

Những arguments của Method mà có giá trị mặc định phải được đặt ở cuối của danh sách argument.

<pre><code class="php">

namespace Vendor\Package;

class ClassName {
    public function foo($arg1, &amp;$arg2, $arg3 = []) {
        // method body
    }
}
</code></pre>

Danh sách argument có thể được tách thành nhiều dòng, trong đó mỗi dòng theo sau được indent một lần. Khi làm vậy thì argument đầu tiên trong danh sách phải được đặt ở trên một dòng mới, và mỗi dòng chỉ được phép có một argument.

Khi mà danh sách argument được chia làm nhiều dòng, thì dấu đóng ngoặc tròn và dấu mở ngoặc nhọn phải được đặt cùng nhau trên một dòng, với một khoảng trắng ở giữa.

<pre><code class="php">

namespace Vendor\Package;

class ClassName {
    public function aVeryLongMethodName(
        ClassTypeHint $arg1,
        &amp;$arg2,
        array $arg3 = []
    ) {
        // method body
    }
}
</code></pre>

h3(#abstract-final-và-static). 3.5. @abstract@, @final@, và @static@

Khi được sử dụng, @abstract@ và @final@ phải được đặt trước phần khai báo visibility.

Khi được sử dụng, @static@ phải được đặt sau phần khai báo visibility.

<pre><code class="php">

namespace Vendor\Package;

abstract class ClassName {
    protected static $foo;

    abstract protected function zim();

    final public static function bar() {
        // method body
    }
}
</code></pre>

h3(#gọi-method-và-function). 3.6. Gọi Method và Function

Khi gọi một method hay một function, không được phép có khoảng trắng giữa tên của method hay function và dấu mở ngoặc tròn. Không được phép có khoảng trắng sau dấu mở ngoặc tròn. Và không được phép có khoảng trắng trước dấu đóng ngoặc tròn. Trong danh sách argument, không được phép có khoảng trắng trước mỗi dấu phẩy, và phải có một khoảng trắng sau mỗi dấu phẩy.

<pre><code class="php">
bar();
$foo->bar($arg1);
Foo::bar($arg2, $arg3);
</code></pre>

Danh sách argument có thể được tách ra thành nhiều dòng, trong đó mỗi dòng theo sau được indent một lần. Khi làm như vậy thì argument đầu tiên phải được đặt trên một dòng mới, và mỗi dòng chỉ được phép chứa một argument.

<pre><code class="php">
$foo->bar(
    $longArgument,
    $longerArgument,
    $muchLongerArgument
);
</code></pre>

h3(#constant). 3.7. Constant

Constants của class phải được viết hoa toàn bộ và sử dụng gạch dưới ngăn cách giữa các từ. Ví dụ:

<pre><code class="php">

namespace Vendor\Model;

class Foo {
    const VERSION = '7.7';
    const DATE_APPROVED = '2016-09-05';
}
</code></pre>

h2(#control-structures). 4. Control Structures

Những quy tắc chung khi viết Control Structures bao gồm:

* Phải có một khoảng trắng sau control structure keyword
* Không được có một khoảng trắng sau dấu mở ngoặc tròn
* Không được có một khoảng trắng trước dấu đóng ngoặc tròn
* Phải có một khoảng trắng sau đấu đóng ngoặc tròn và trước dấu mở ngoặc nhọn
* Phần thân của structure phải được indent một lần
* Dấu đóng ngoặc nhọn phải được đặt trên một dòng mới sau phần thân

Phần thân của mỗi structure phải được đặt trong dấu đóng mở ngoặc kép.

h3(#if-elseif-else). 4.1. @if@, @elseif@, @else@

Một @if@ structure được viết như sau. Hãy chú ý đến vị trí của dấu ngoặc tròn, khoảng trắng, dấu ngoặc nhọn. @else@ và @elseif@ được đặt trên cùng một dòng với dấu đóng ngoặc nhọn của phần body phía trước.

<pre><code class="php">
if ($expr1) {
    // if body
} elseif ($expr2) {
    // elseif body
} else {
    // else body;
}
</code></pre>

Từ khoá @elseif@ nên được dùng thay cho @else if@, để mọi control keywords chỉ là một từ đơn. Chú ý, tránh sử dụng cấu trúc if else lồng nhau quá nhiều.

h3(#switch-case). 4.2. @switch@, @case@

Một @switch@ structure được viết như sau. Phần @case@ phải được indent một lần so với @switch@, và @break@ keyword (hay các keyword ngắt khác) phải được indent giống với phần thân của @case@. Phải có một comment kiểu như @// no break@ nếu phần thân của @case@ không trống, và được cố tình cho qua (không có break)

<pre><code class="php">
switch ($expr) {
    case 0:
        echo 'First case, with a break';
        break;
    case 1:
        echo 'Second case, which falls through';
        // no break
    case 2:
    case 3:
    case 4:
        echo 'Third case, return instead of break';
        return;
    default:
        echo 'Default case';
        break;
}
</code></pre>

h3(#while-do-while). 4.3. @while@, @do while@

Chú ý: Hạn chế sử dụng cấu trúc @do while@, sử dụng @while do@ hoặc làm cách khác nếu có thể.

Một câu lệnh @while@ được viết như sau.

<pre><code class="php">
while ($expr) {
    // structure body
}
</code></pre>

Tương tự như vậy, một câu lệnh @do while@ được viết như sau. Hãy chú ý vào vị trí của dấu ngoặc tròn, khoảng trắng và dấu ngoặc nhọn.

<pre><code class="php">
do {
    // structure body;
} while ($expr);
</code></pre>

h3(#for). 4.4. @for@

<pre><code class="php">
for ($i = 0; $i < 10; $i++) {
    // for body
}
</code></pre>

h3(#foreach). 4.5. @foreach@

<pre><code class="php">
foreach ($iterable as $key => $value) {
    // foreach body
}
</code></pre>

h3(#try-catch). 4.6. @try@, @catch@

<pre><code class="php">
try {
    // try body
} catch (FirstExceptionType $e) {
    // catch body
} catch (OtherExceptionType $e) {
    // catch body
}
</code></pre>

h2(#closures). 5. Closures

Closures phải được định nghĩa mới một khoảng trắng phía sau keywork @function@, và một khoảng trắng ở phía trước cũng như phía sau của keywork @use@.

Dấu mở ngoặc ngọn phải được đặt ở cùng dòng, và dấu đóng ngoặc nhọn phải được đặt ở một dòng mời phía sau phần thân.

Không được phép có một khoảng trắng ở phía sau dấu mở ngoặc tròn của phần khai báo danh sách argument hay variable, và không được phép có một khoảng trắng ở phía trước dấu đóng ngoặc tròn của phần khai báo danh sách argument hay variable.

Trong danh sách arugment hay variable, không được phép có khoảng trắng trước mỗi dấu phẩy, và phải có một khoảng trắng phía sau mỗi dấu phẩy.

Arguments của Closure mà có giá trị mặc định thì phải được đặt ở cuối của danh sách argument.

Cách định nghĩa một closure trông như sau.

A closure declaration looks like the following. Hãy chú ý vào vị trí của dấu ngoặc tròn, dấu phẩy, khoảng trắng và dấu ngoặc nhọn.

<pre><code class="php">

$closureWithArgs = function ($arg1, $arg2) {
    // body
};

$closureWithArgsAndVars = function ($arg1, $arg2) use ($var1, $var2) {
    // body
};
</code></pre>

Danh sách argument và danh sách variable có thể được tách ra làm nhiều dòng, trong đó mỗi dòng theo sau được indent một lần. Khi làm như vậy thì argument hay variable đầu tiên phải được đặt ở trên một dòng mới, và mỗi dòng chỉ được phép chứa một argument hay một variable.

Khi mà kết thúc của danh sách (kể cả arguments hay variables) được chia thành nhiều dòng, thì dấu đóng ngoặc tròn và dấu mở ngoặc nhọn phải được đặt cùng nhau trên một dòng, với một khoảng trắng ở giữa.

Dưới đây là những ví dụ về các closures có và không có danh sách argument hay variable được chia thành nhiều dòng.

<pre><code class="php">

$longArgs_noVars = function (
    $longArgument,
    $longerArgument,
    $muchLongerArgument
) {
   // body
};

$noArgs_longVars = function () use (
    $longVar1,
    $longerVar2,
    $muchLongerVar3
) {
   // body
};

$longArgs_longVars = function (
    $longArgument,
    $longerArgument,
    $muchLongerArgument
) use (
    $longVar1,
    $longerVar2,
    $muchLongerVar3
) {
   // body
};

$longArgs_shortVars = function (
    $longArgument,
    $longerArgument,
    $muchLongerArgument
) use ($var1) {
   // body
};

$shortArgs_longVars = function ($arg) use (
    $longVar1,
    $longerVar2,
    $muchLongerVar3
) {
   // body
};
</code></pre>

Chú ý rằng những quy tắc trên còn được áp dụng khi một closure được sử dụng trục tiếp như một argument trong một lời gọi hàm hay method.

<pre><code class="php">
$foo->bar(
    $arg1,
    function ($arg2) use ($var1) {
        // body
    },
    $arg3
);
</code></pre>

h2(#một-số-quy-tắc-khác). 6. Một số quy tắc khác

* Sử dụng @.@ thay cho @/@ để phân cách đường dẫn.

<pre><code class="php">
AAFW::import('jp.aainc.aafw.base.aafwPOSTActionBase');
</code></pre>


* câu lệnh @if@ dù chỉ có một dòng vẫn phải có dấu đóng mở ngoặc và xuống dòng. Ví dụ:

<pre><code class="php">
 if (true) {
    return true;
 }
</code></pre>


* các ký tự gán @=@, @=>@ nên để thẳng hàng.

<pre><code class="php">
 $result = [
       "entries"  => $entries,
       "page"     => $this->page,
       "count"    => $this->count,
       "has_next" => $has_next,
 ];
</code></pre>


* các method phức tạp, khó hiểu nên bổ sung comment.
* hạn chế sử dụng toán tử 3 ngôi @?:@ mà nên thay bằng @if else@.

h3. Others (Continue...)

+ Khi viết 1 hàm có ý nghĩa hoàn toàn khác, không liên quan đến các hàm khác thì cần tạo 1 lớp mới cho hàm này 
+ Đặt tên biến hoặc tên hàm cần rõ nghĩa, đúng mục đích sử dụng
+ Hạn chế bị lặp code, cần thiết có thể viết hàm riêng để thực hiện
+ Giảm tối đa số lần truy vấn cơ sở dữ liệu
+ Loại bỏ những code thừa, không cần thiết, tối ưu hoá performance
+ Sắp xếp thứ tự sử lý code hợp lý
+ Tận dụng tối đa đặc tính của lập trình hướng đối tượng để tối ưu code (tính kế thừa)
+ Tham số cần cân nhắc tình toàn cục và phù hợp với từng hàm


+ Cần integration test sau mỗi lần xử lý feedback
+ Đồng nhất tên file và tên class sử dụng
+ Validate tất cả các trường hợp tai function validate, ko check ở Action.
+ Không import các thư viện, class không cần thiết.
+ Ném tối đa 2 phép so sánh trên câu điều kiện if …
+ Việc lấy dữ liệu, gán dữ liệu trong một hàm cần được thực hiện tuần tự, không nên xử lý lộn xộn chỗ thì gán chỗ thì lấy rồi lại gán,…
+ Thêm PHP Doc cho mỗi phương thức trong class Service.
+ Những đoạn xử lý mình copy của người khác cần phải hiểu mục đích làm gì? không biết sẽ cần confirm.

h3. Others (Continue...)

1. Phương thức lấy dữ liệu từ DB mình ko sử dụng là “get" nữa mà dùng "find”.
X   getEgiftUser()
O   findEgiftUser()


2. Định nghĩa EntityStore sẽ dùng thêm store vào cuối mỗi biến.
X   $this->egift_users = $this->getModel(‘EgiftUsers’);
O   $this->egift_user_store = $this->getModel(‘EgiftUsers’);

3. Nếu phương thức truyền vào parameter là các biến cụ thể thì trên phương thức mình thêm By…[biến đó]….
X  $this->findEgiftUser($cp_action_id, $cp_user_id)
O  $this->findEgiftUserByCpActionIdAndCpUserId($cp_action_id, $cp_user_id)

4. Nếu phương thức truyền vào parameter là một mảng các giá trị thì mình không cần By.
O  $this->findEgiftUser($filter = array())

5. filter không để ’s’
X  filters
O  filter

6. Định nghĩa mỗi entity_store cần khai báo PHPDoc
/** @var EgiftUsers $egift_user_store */

public function __construct() {
       $this->egift_user_store = $this->getModel(‘EgiftUsers’);
}

7. Các phương thức liên quan trực tiếp đến Entity thì truyền vào là một object.
X public function saveEgiftUserData($egift_user_data) {}
O public function saveEgiftUser(EgiftUser $egift_user) {}

8. Vì số ký tự dành cho tên biến, tên method là có giới hạn, có trường hợp không biển hiện hết ý nghĩa.
Khi đó cần thêm comment thích hợp để dễ hiểu hơn
