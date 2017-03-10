# Unit Test tutorial

## Unit Test in PHP

Đầu tiên, cần cài đặt PHPUnit để viết và chạy Unit Test. Xem hướng dẫn cài đặt tại
##### https://phpunit.de/index.html
##### http://tech.basicinc.jp/php/2013/08/18/php_composer/

Các nguyên tắc khi viết test với PHPUnit:

*  Các  class test nên extend từ class PHPUnit_Framework_TestCase. Điều này cho phép nó có quyền sử dụng các chức năng có sẵn như các method setUp() và teardown().
* Tên của class test cần giống với tên của class đang test. Ví dụ, để test RemoteConnect thì tên sẽ là RemoteConnectTest.
* Khi tạo method test, phải luôn bắt đầu bằng "test" (như testDoesLikeWaffles(). Các methods cần phải được public.
* Các methods test sẽ không nhận bất kỳ tham số nào. Khi viết test, cần làm chúng càng unit càng tốt, bỏ vào đó những gì chúng cần. Điều này đôi khi có thể gây chút phiền toái, nhưng nó sẽ làm mọi thứ sáng sủa và hiệu quả hơn.

Ví dụ, cần viết test cho class RemoteConnect.php như dưới đây.

<pre><code class="php">
<?php
class RemoteConnect
{
    public function connectToServer($serverName=null)
    {
        if($serverName==null){
            throw new Exception("That's not a server name!");
        }
        $fp = fsockopen($serverName,80);
        return ($fp) ? true : false;
    }

    public function returnSampleObject()
    {
        return $this;
    }
}
?>
</code></pre>

Nếu chúng ta test chức năng này để tạo một request đến remote server, thì test của chúng ta sẽ như sau:

<pre><code class="php">
<?php

require_once('RemoteConnect.php');

class RemoteConnectTest extends PHPUnit_Framework_TestCase
{
    public function setUp(){ }
    public function tearDown(){ }

    public function testConnectionIsValid()
    {
        // test to ensure that the object from an fsockopen is valid
        $connObj = new RemoteConnect();
        $serverName = 'www.google.com';
        $this->assertTrue($connObj->connectToServer($serverName) !== false);
    }
}
?>
</code></pre>

*Giải thích:* 

Hai methods đầu tiên - _setUp_ và _tearDown_ - là chức năng sẵn có của class PHPUnit_Framework_TestCase. Chúng là các hàm trợ giúp được thực thi như một phần của một quá trình test bình thường. Chúng chạy trước và sau khi tất cả các bài test đã thực hiện xong.

Nhìn vào method _testConnectionIsValid_, method này thiết lập môi trường bằng cách tạo ra một đối tượng mới của class _RemoteConnect_, và gọi _connectToServer_ trên đó.

_assertTrue_ là một trong những hàm trợ giúp của PHPUnit. Tất cả những gì nó làm là kiểm tra xem biểu thức Boolean có _true_ hay _false_. Các hàm trợ giúp khác có thể kiểm thử thuộc tính của đối tượng, sự tồn tại của file, sự hiện diện của một key trong một mảng. Trong trường hợp này, chúng ta cần chắc chắn rằng kết quả của _connectToServer_ không phải là _false_ - có nghĩa là kết nối của chúng ta đã thất bại vì một lý do nào đó.

*Chạy test*

Chạy test thì chỉ cần gọi phpunit và trỏ nó vào test. 

<pre>
phpunit /path/to/tests/RemoteConnectTest.php
</pre>

Với mỗi test trong test case, PHPUnit chạy chúng lần lượt và tập hợp một vài thống kê như pass, fail, số bài test và số assertions đã thực hiện. Dưới đây là một ví dụ về đầu ra từ ví dụ ở trên:

<pre><code class="c">
PHPUnit 3.4 by Sebastian Bergmann
.
Time: 1 second
Tests: 1, Assertions: 1, Failures 0
</code></pre>


Với mỗi bài test được chạy, có thể bạn sẽ nhìn thấy một dấu chấm (.) nếu thành công (như trên), "F" nếu thất bại, "I" nếu việc test chưa hoàn thành, hay "S" nếu nó được bỏ qua.

Theo mặc định, PHPUnit được cấu hình để chạy một tập các bài test cùng một lúc và báo cáo lại toàn bộ số liệu thống kê.


> Dưới đây là danh sách một số assertions phổ biến mà bạn sẽ thường dùng:

* AssertTrue/AssertFalse Kiểm tra đầu vào để xác minh nó là true hay false;
* AssertEquals Kiểm tra kết quả dựa theo các đầu vào khác;
* AssertGreaterThan Kiểm tra kết quả để xem nó có lớn hơn một giá trị hay không (có cả LessThan, GreaterThanOrEqual, và LessThanOrEqual);
* AssertContains Kiểm tra xem đầu vào có chứa một giá trị nào đó;
* AssertType Kiểm tra xem biến là kiểu nào;
* AssertNull Kiểm tra xem một biến là null;
* AssertFileExists Xác minh sự tồn tại của một file;
* AssertRegExp Kiểm tra đầu vào dựa theo một biểu thức chính quy

Ví dụ, nếu chúng ta muốn lấy lại một đối tượng từ một method (như method returnSampleObject) và muốn xem nó có phải đối tượng của một class đặc biệt hay không

<pre><code class="php">
<?php

function testIsRightObject() {
    $connObj = new RemoteConnect();
    $returnedObject = $connObj->returnSampleObject();
    $this->assertType('remoteConnect', $returnedObject);
}

?>
</code></pre>

*One test, one assertion*

Với mỗi test, chỉ có thể có một check hay một assertion. 

Tuy nhiên một số developers nghĩ rằng điều này có thể làm lãng phí không gian test. Sau đây là một ví dụ:

<pre><code class="php">
<?php

public function testIsMyString(){
    $string = “Mostly Harmless”;
    $this->assertGreaterThan(0,strlen($string));
    $this->assertContains(“42”,$string);
}

?>
</code></pre>

Ví dụ testIsMyString đang test hai điều khác nhau. Đầu tiên, nó kiểm tra xem chuỗi là noempty (độ dài lớn hơn 0), và sau đó kiểm tra xem chuỗi có chứa số "42." Ngay lập tức, bạn có thể thấy nó sẽ trở nên phức tạp: nếu là chuỗi thì test sẽ thất bại, ví dụ "fortytwo". Nhưng bạn cũng sẽ thấy lỗi tương tự như vậy nếu chuỗi rỗng, và nó sẽ gây ra một lỗi hoàn toàn khác. Kết quả "fail" có thể dễ gây nhầm lẫn và bối rối so với kết quả thực sự nó đưa ra.

*Refference* 
https://www.sitepoint.com/tutorial-introduction-to-unit-testing-in-php-with-phpunit/

## Unit Test in Monipla