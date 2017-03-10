# Readable Code

Be careful with attentions as below:

## 1. Avoid misleading processing, variable names, method names, class names

*Bad Code*
<pre><code class="php">
class CampaignUserService extends aafwServiceBase {                                 
    private $campaign_users;                                                        
 
    public function __construct() {
        $this->campaign_users = $this->getModel('CampaignUsers');
    }
     
    public function findUser($filter = array()) {         
        $this->campaign_users->findOne($filter);
    }
}
</code></pre>
*Good Code*
<pre><code class="php">
class CampaignUserService extends aafwServiceBase {
    /** @var CampaignUsers $campaign_user_store */                                       // ※ Add PHPDoc when declared variables
    private $campaign_user_store;                                                        // ※ Use postfix 「_store」to express a variable be stored at EntityStore
 
    public function __construct() {
        $this->campaign_user_store = $this->getModel('CampaignUsers');
    }
     
    /**
     * @param $filter
     * @return entity
     */
    public function findUser($filter = array()) {                                        // ※  When obtain data from Database, please use 「find」, don't  use「get」
        return $this->campaign_user_store->findOne($filter);
    }
}
</code></pre>

*Use @find@ instead of @get@ when obtain data from Database and should express object need to find in method name*
NG
↓
<pre><code class="php">
     /**
     * @param $campaign_id
     * @param $user_id
     * @return entity
     */
    public function getCampaignUser($campaign_id, $user_id) {     
        $filter = array(
            'campaign_id' => $campaign_id,
            'user_id'     => $user_id
        );                   
        $campaign_user = $this->campaign_user_store->findOne($filter);
        return $campaign_user
    }
</code></pre>
OK
↓
<pre><code class="php">
     /**
     * @param $campaign_id
     * @param $user_id
     * @return entity
     */
    public function findCampaignUserByCampaignIdAndUserId($campaign_id, $user_id) {
        $filter = array(
            'campaign_id' => $campaign_id,
            'user_id'     => $user_id
        );                         
        $campaign_user = $this->campaign_user_store->findOne($filter);
        return $campaign_user
    }
</code></pre>

*Clearly update what for what*
NG
↓
<pre><code class="php">
    /**
     * @param array $egift_user_data
     * @return mixed|null
     */
    public function updateEgiftUserData($egift_user_data = array()) {
         // body text
    }
</code></pre>
OK
↓
<pre><code class="php">
    /**
     * @param EgiftUser $egift_user
     * @param array $egift_user_data
     * @return mixed|null
     */
    public function updateEgiftUser(EgiftUser $egift_user, $egift_user_data = array()) {
         // body text
    }
</code></pre>

*Clearly method name to save an object (Entity) into database*
NG
↓
<pre><code class="php">
    /**
     * @param $egift_user_data
     * @return mixed
     */
    public function saveEgiftUserData($egift_user_data) {
        return $this->egift_user_store->save($egift_user_data);
    }
</code></pre>

OK
↓
<pre><code class="php">
    /**
     * @param EgiftUser $egift_user
     * @return mixed
     */
    public function saveEgiftUser(EgiftUser $egift_user) {
        return $this->egift_user_store->save($egift_user);
    }
</code></pre>




## 2. Add comments into complex processing

Complex processing, variable names, method names, classes names that is difficult to express by a short name, 
Please add a comment instead of using a long name or short name (not meaningful)

*Bad Code*
<pre><code class="php">
class CpAction extends aafwEntityBase {
    const PREFILL_FLG_IGNORE    = 0;
    const PREFILL_FLG_FILL      = 1;

    ...
}
</code></pre>
*Good Code*
<pre><code class="php">
class CpAction extends aafwEntityBase {
    const PREFILL_FLG_IGNORE    = 0;    // add comments with complex variables 
    const PREFILL_FLG_FILL      = 1;    // add comments with complex variables 

    ...
}
</code></pre>

*Bad Code*
<pre><code class="php">
class CpRetypeAddressFormExpiredNotification extends BrandcoBatchBase {
    ...
}
</code></pre>
*Good Code*
<pre><code class="php">
/**
 * Batch send a notification email to inform deadline input shipping address
 * Class CpRetypeAddressFormExpiredNotification
 */
class CpRetypeAddressFormExpiredNotification extends BrandcoBatchBase {
    ...
}
</code></pre>

## 3. Simplifying Loops and Logic

### 3.1 Making Control Flow Easy to Read

Make all your conditionals, loops, and other changes to control flow as “natural” as possible—written in a way that doesn’t make the reader stop and reread your code.

* *The order of arguments of conditionals*

- Left-hand side: The expression “being interrogated,” whose value is more in flux.
- Right-hand side: The expression being compared against, whose value is more constant.
_[Vietsub]
- Left-hand side: Phần bên trái của câu điều kiện biểu thị đối tượng đang đem đi so sánh, thông thường nó là các biến được đem đi so sánh.
- Right-hand side: Phần bên phải của câu điền kiện biểu thị gía trị làm đối số so sánh, thông thường nó là các hằng hoặc giá trị được biết từ trước._

Example 1:
<pre><code class="php">
if ($length >= 100) {
    // Todo
}
</code></pre>
is more readable than 
<pre><code class="php">
if (100 <= $length) {
    // Todo
}
</code></pre>

Example 2:
<pre><code class="php">
if ($received_value < $expected_value) {
    // Todo
}
</code></pre>
is more readable than 
<pre><code class="php">
if ($expected_value > $received_value) {
    // Todo
}
</code></pre>

* *The order of if/else blocks*

Below air some basic cases there are good reasons to prefer on order over the other:
- Prefer dealing with the positive case first instead of the negative
- Prefer dealing with the simpler case first to get it out of the way
- Prefer dealing with the more interesting / dangerous or conspicuous case first
_[Vietsub]
- Ưu tiên các trường hợp positive
- Ưu tiên các trường hợp đơn giản để suy ra kết quả cuối cùng.
- Ưu tiên các trường hợp thú vị, nguy hiểm hoặc dễ thấy đầu tiên hơn._

Example:

<pre><code class="php">
if ($received_value == $expected_value) {
    // Case one ...
} else {
    // Case two ...
}
</code></pre>
is more readable than 
<pre><code class="php">
if ($received_value != $expected_value) {
    // Case one ...
} else {
    // Case two ...
}
</code></pre>

But 
<pre><code class="php">
if (!$cp_actions->validate()) {
    // Log the error ...
} else {
    foreach ($cp_actions as $element) {
        // Todo
    }
}
</code></pre>
is more readable than 
<pre><code class="php">
if ($cp_actions->validate()) {
    foreach ($cp_actions as $element) {
        // Todo
    }
} else {
    // Log the error ...
}
</code></pre>
_[Vietsub]
Mặc dù positive được ưu tiên hơn nagative nhưng đối với nội dung đơn giản dễ nhìn thấy kết quả cuối cùng hơn sẽ dược ưu tiên thực hiện trước._

* *The ?: Conditional Expression (Ternary Operator)*

- The ternary operator used only simple cases and to minimize the number of lines.
- The ternary operator shouldn't be used in complex cases (should use conditional expression instead of it)
- By default, use an if/else. The ternary ?: should be used only for the simplest cases.
=> Instead of minimizing the number of lines, a better metric is to minimize the time needed for someone to understand it.

Example
Readable↓
<pre><code class="php">
$time_str = ($hour >= 12) ? "PM" : "AM";
</code></pre>

Unreadble↓
<pre><code class="php">
return $received_value > $expected_value ? $received_value * ($expr1) : $expected_value / ($expr2);
</code></pre>
→ OK

* *Avoid do/while Loops*

We don't use do/while Loops in Monipla system.

* *Returning Early from a Function*

-  Returning early from a function is perfectly fine—and often desirable
[Vietsub]
- Việc sử dụng câu lệnh return sớm trong một hàm là readable hơn việc tạo một biến chung sau đó return ở cuối.
Example: 
<pre><code class="php">
public boolean isSubString(String $str, String $substr) {
    if ($str == null || $substr == null) {
        return false; 
    }
    if ($substr.equals("")) {
        return true;
    }
    ...
}
</code></pre>

* *Minimize Nesting*

- Deeply nested code is hard to understand. So don't use deeply nested code as possible
- Look at your code from a fresh perspective when you're making changes. Step back and look at it as a whole.
_[Vietsub] 
- Các đoạn code lồng nhau rất khó hiểu nên hạn chế hết mức có thể các đoạn code này.
- Có rất nhiều trường hợp developer thêm một số đoạn code vào trong hàm hay file có sẵn để xử lý cho một trường hợp nào đó.
   Đoạn code này nếu diff so với master sẽ rất clean và dê hiểu, như nhìn tổng thể cả hàm, file đó sẽ thấy phát sinh vấn đề code lồng nhau.
   Và những người sau này đọc đến đó sẽ rất khó hiểu.
   Vì thế đối với mỗi trường hợp thêm code vào hàm, file đã tồn tại , cần nhìn lại tổng thể xem code đã readable hay chưa.
    Nếu chưa, thì cần improve cả hàm hay file đó nếu ko có sự lựa chọn khác (mặc dù ảnh hưởng đến nhiều chỗ khác)_

Example:

Original Code → This code is perfectly understandable
<pre><code class="php">
if ($user_result == SUCCESS) {
    reply.writeErrors("");
} else {
    reply.writeErrors($user_result);
}
reply.done();
</code></pre>

Additional Code → This code is perfectly understandable
<pre><code class="php">
    if ($permission_result != SUCCESS) {
        reply.writeErrors("error reading permissions");
        reply.done();
        return;
    }
</code></pre>
Put additional code into → Unreadable
<pre><code class="php">
if ($user_result == SUCCESS) {
    if ($permission_result != SUCCESS) {
        reply.writeErrors("error reading permissions");
        reply.done();
        return;
    }
    reply.writeErrors("");
} else {
    reply.writeErrors($user_result);
}
reply.done();
</code></pre>
↓ 
This change makes sence the programmar had a new chunk of code to insert. And the "diff" of this change is very clean - it looks like a simple change.
But when someone else comes across the code later, It's not readable.

* *Removing Nesting by Returning Early*

Nesting like this can be removed by handling the “failure cases” as soon as possible and returning early from the function:

<pre><code class="php">
if ($user_result != SUCCESS) {
    reply.writeErrors($user_result);
    reply.done();
    return;
}
if ($permission_result != SUCCESS) {
    reply.writeErrors("error reading permissions");
    reply.done();
    return;
}
reply.writeErrors("");
reply.done();
</code></pre>

* *Removing Nesting Inside Loops*
The technique of returning early isn’t always applicable. So Inside a loop, the analogous technique to returning early is to continue:
Example:
<pre><code class="php">
for ($i = 0; $i < count($results); $i++) {
    if ($results[$i] != NULL) {
        $non_null_count++;
        if ($results[$i]->name != "") {
            // todo
        }
    }
    ...
}
</code></pre>
Change to bellow:
<pre><code class="php">
for ($i = 0; $i < count($results); $i++) {
    if ($results[$i] == NULL) {
        continue;
    }
    $non_null_count++;
    if ($results[$i]->name == "") {
        continue;
    }
    // todo
    ...
}
</code></pre>

### 3.2 Breaking Down Giant Expressions

The main idea that we need to break down your giant expressions is "Break down your giant expressions into more digestible pieces".

* *Explaining Variables*

Create a extra variable that captures a smaller expression to help code more readable.

Example:

<pre><code class="php">

if ( $line.split(':')[0].strip() == "root") {
   // to do
}

</code></pre>

Here is the same code, now with an explaining variable:

<pre><code class="php">
$username = $line.split(':')[0].strip();

if( $username == "root") {
   // to do
}
</code></pre>

* *Summary Variables*

We can summary variables if its purpose  is simply  to replace a larger code with an smaller name that can be managed and thought about more easily.

Example: 

<pre><code class="php">
if  ($request.user.id == $document.owner_id)  {
// user can edit this document...
}
...
if  ($request.user.id != $document.owner_id)  {
// document is read-only...
}
</code></pre>

The expression $request.user.id == $document.owner_id  has five variables, so it takes a little extra time to think about. So, it can summary like below:

<pre><code class="php">
final boolean $user_owns_document = ($request.user.id == $document.owner_id);

if  ($user_owns_document)  {
// user can edit this document...
}
...
if  (!$user_owns_document)  {
// document is read-only...
}
</code></pre>

* *Using De Morgan’s Laws*

We can make a boolean expression more readable by using De Morgan's Laws

Example:

<pre><code class="php">
if (!($file_exists && !$is_protected)) Error("Sorry, could not read file.");
</code></pre>

It can be rewritten to:

<pre><code class="php">
if (!$file_exists || $is_protected) Error("Sorry, could not read file.");
</code></pre>

* *Breaking Down Giant Statements*

For example, the following JavaScript code is a giant statements example:

<pre><code class="javascript">
var update_highlight = function (message_num) {
if ($("#vote_value" + message_num).html() === "Up") {
  $("#thumbs_up" + message_num).addClass("highlighted");
  $("#thumbs_down" + message_num).removeClass("highlighted");
} else if ($("#vote_value" + message_num).html() === "Down") {
  $("#thumbs_up" + message_num).removeClass("highlighted");
  $("#thumbs_down" + message_num).addClass("highlighted");
} else {
  $("#thumbs_up" + message_num).removeClass("highighted");
  $("#thumbs_down" + message_num).removeClass("highlighted");
}
};
</code></pre>

The individual expressions in this code aren’t that big, but when placed all together, it forms one giant statement.
It can be rewritten to:

<pre><code class="javascript">
var update_highlight = function (message_num) {
var thumbs_up = $("#thumbs_up" + message_num);
var thumbs_down = $("#thumbs_down" + message_num);
var vote_value = $("#vote_value" + message_num).html();
var hi = "highlighted";
};
if (vote_value === "Up") {
  thumbs_up.addClass(hi);
  thumbs_down.removeClass(hi);
} else if (vote_value === "Down") {
  thumbs_up.removeClass(hi);
  thumbs_down.addClass(hi);
} else {
  thumbs_up.removeClass(hi);
  thumbs_down.removeClass(hi);
}
</code></pre>

### 3.3 Variables and Readability

#### 3.3.1 *Eliminating Variables*

We can eliminate variables that don’t improve readability. When a variable like this is removed, the new code is more concise and just as easy to understand.

  * *Useless Temporary Variables*

In the following snippet of Python code, consider the now variable:

<pre><code class="python">
now = datetime.datetime.now()
root_message.last_view_time = now
</code></pre>

It is unecessaty because:

 * It isn’t breaking down a complex expression.
 * It doesn’t add clarification—the expression datetime.datetime.now() is clear enough.
 * It’s used only once, so it doesn’t compress any redundant code.

Without now , the code is just as easy to understand:

<pre><code class="python">
root_message.last_view_time = datetime.datetime.now()
</code></pre>

* *Eliminating Intermediate Results*
 
Here’s an example of a JavaScript function that removes a value from an array:

<pre><code class="javascript">
var remove_one = function (array, value_to_remove) {
      var index_to_remove = null;
      for (var i = 0; i < array.length; i += 1) {
           if (array[i] === value_to_remove) {
              index_to_remove = i;
              break;
           }
       }
     if (index_to_remove !== null) {
        array.splice(index_to_remove, 1);
     }
};
</code></pre>

It can be rewritten to:

<pre><code class="php">
var remove_one = function (array, value_to_remove) {
      for (var i = 0; i < array.length; i += 1) {
           if (array[i] === value_to_remove) {
              array.splice(i, 1);
              return;
           }
       }
};
</code></pre>

[Vietsub] Ở đây, *index_to_remove* là 1 kết quả trung gian bị thừa. Chúng ta có sẽ bỏ nó đi để làm cho code ngắn gọn hơn.

* *Eliminating Control Flow Variables*

*Bad code*

<pre><code class="php">
$done = false;
while (/* condition */ && !$done) {
...
  if (...) {
    $done = true;
    continue;
  }
}
</code></pre>

*Good code*

<pre><code class="php">
while (/* condition */) {
...
  if (...) {
  break;
  }
}
</code></pre>

[Vietsub] Ở đây, biến *$done* đánh dấu 1 luồng xử lý không cần thiết. Chúng ta có thể bỏ nó đi.

## 4. Surface-Level Improvements

### 4.1. Packing Information into Names

*Choosing specific words*
Choosing words that are very specific and avoiding “empty” words.

Bad Name ("size" doesn’t convey much information)
<pre><code class="php">
class BinaryTree {
    private $size;
    ...
}
</code></pre>

Good Name (more specific name)
<pre><code class="php">
class BinaryTree {
    private $height;
    private $num_nodes;
    private $memory_bytes;
    ...
}
</code></pre>
It’s better to be clear and precise than to be cute.

*Avoiding generic names (or knowing when to use them)*
Pick a name that describes the entity’s value or purpose.
Avoid the name doesn’t pack much information. Instead, use a name that describes the variable’s value.

Bad Code
<pre><code class="php">
function perimeterOfPolygon($v) {
    $retval = 0;
    for ($i = 0; $i < count($v); $i++) {
        $retval += v[i];
    }

    return $retval;
}
</code></pre>

Good Code
<pre><code class="php">
function perimeterOfPolygon($v) {
    $sum_of_edge = 0;
    for ($i = 0; $i < count($v); $i++) {
        $sum_of_edge += v[i];
    }

    return $sum_of_edge;
}
</code></pre>

*Using concrete names instead of abstract names*

*Attaching extra information to a name, by using a suffix or prefix*
Values with Units or Other Important Attributes

Bad Code
<pre><code class="php">
protected html;

function start($delay) {
    ...
}

function createCache($size) {
    ...
}
</code></pre>

Good Code
<pre><code class="php">
protected html_utf8;

function start($delay_secs) {
    ...
}

function createCache($size_mb) {
    ...
}
</code></pre>

*Deciding how long a name should be*: Would a new teammate understand what the name means?

*Using name formatting to pack extra information*

Good example
<pre><code class="php">
UPPER_CASE_FOR_CONSTANT  = '';
$snack_case_for_variable = '';

function camelCaseForFunctionName() {
    ...
}
</code></pre>

### 4.2. Names That Can’t Be Misconstrued

*Actively scrutinize your names by asking yourself, “What other meanings could someone interpret from this name?”*
*The clearest way to name a limit is to put max_ or min_ in front of the thing being limited*
- A lot of English words are ambiguous when it comes to programming, such as filter , length , and limit .
- The best names are resistant to misinterpretation.
- To defining an upper or lower limit for a value, max_ and min_ are good prefixes to use. For inclusive ranges, first and last are good. For inclusive/exclusive ranges, begin and end are best because they’re the most idiomatic.
- Use words like is and has to make it clear that it’s a boolean. Avoid negated terms (e.g., disable_ssl ).

Bad Code
<pre><code class="php">
const CART_TOO_BIG_LIMIT = 10;

function printIntegerRange($start, $stop) {        // Does this print from $start to $stop-1 or $stop (or something else)?
    ...
}

$read_password = true;    // In this case, it’s best to avoid the word “read,” and name it need_password or user_is_authenticated instead.
$disable_ssl   = false;   // should not use negative name for boolean
</code></pre>

Good Code
<pre><code class="php">
const MAX_ITEMS_IN_CART = 10;

function printIntegerRange($first, $last) {
    ...
}

$user_is_authenticated = true; 
$use_ssl               = false; 
</code></pre>

### 4.3. Aesthetics

*If multiple blocks of code are doing similar things, try to give them the same silhouette.Edit this section*
*Aligning parts of the code into “columns” can make code easy to skim through.Edit this section*
*If code mentions A, B, and C in one place, don’t say B, C, and A in another. Pick a meaningful order and stick with it.*
*Use empty lines to break apart large blocks into logical “paragraphs.”*

<pre><code class="php">
class CommentUserService extends aafwServiceBase {
    const LINE_WIDTH_PC = 650;
    const LINE_WIDTH_SP = 250;

    const DISPLAY_20_ITEMS  = 20;
    const DISPLAY_50_ITEMS  = 50;
    const DISPLAY_100_ITEMS = 100;

    const INTERNAL_COMMENT_LIMIT_DEFAULT_KEY    = 0;
    const EXTERNAL_COMMENT_LIMIT_LEVEL_1_KEY    = 1;
    const EXTERNAL_COMMENT_LIMIT_LEVEL_2_KEY    = 2;
    const EXTERNAL_COMMENT_LIMIT_LEVEL_3_KEY    = 3;

    public static $display_items_array = array(
        self::INTERNAL_COMMENT_LIMIT_DEFAULT_KEY => self::EXTERNAL_COMMENT_LIMIT_DEFAULT_VALUE,
        self::EXTERNAL_COMMENT_LIMIT_LEVEL_1_KEY => self::EXTERNAL_COMMENT_LIMIT_LEVEL_1_VALUE,
        self::EXTERNAL_COMMENT_LIMIT_LEVEL_2_KEY => self::EXTERNAL_COMMENT_LIMIT_LEVEL_2_VALUE,
        self::EXTERNAL_COMMENT_LIMIT_LEVEL_3_KEY => self::EXTERNAL_COMMENT_LIMIT_LEVEL_3_VALUE
        
    );
    ...
}
</code></pre>


### 4.4. Knowing What to Comment

*Don't comment on fact that can be derivered quickly from the code it seft*
*Don't comment just for the Sake of Commenting*
*Don't comment Bad Names -- Fix the names Instead*
*Summary comment*
*Summarize blocks of code with comments so that the reader doesn't get lost in the detail*

Bad Comment
<pre><code class="php">
// increase valiable by 1
$integet = $integer + 1;

// this function for searching user information by user id
public function getUserInformationById() {
     ...
}

// this function for searching user information by user id
 public function geData() {
     ...
}
</code></pre>

Good Comment
<pre><code class="php">
public function findUserInformationById() {
     ...
}

// swap 2 elements in an array 
$temp = $array[1];
$array[1] = $array[2];
$array[2] = $temp;

// this blocks is for searching User Data From SESSION
$user_email = $this->getUserEmailFromSession($SESSION);
$user_id    = $this->getUserIdByUserEmail($user_email);
$user_data  = $this->getUserDataByUserId($user_id);
</code></pre>

### 4.5. Making Comments Precise and Compact

*Keep comments Compact*
Bad Comment
<pre><code class="php">
//removing invalid characters ((“\\/:*?\”<>|") ) from a string
$string = $this->removeNoneUtf8Character($string);
//use it for FileName
$FileName = $string . 'php';
</code></pre>

Good Comment
<pre><code class="php">
// remove all the illegal character from string  to use it as a FileName
$string = $this->removeNoneUtf8Character($string);
$FileName = $string . 'php';
</code></pre>

*Avoid Ambiguous Pronouns*
Bad Comment
<pre><code class="php">
//Insert the data in to the cache, but check if it's too big
</code></pre>

Good Comment
<pre><code class="php">
// If the data is small enough, insert it in to the cache
</code></pre>

*Describe Behavior Precisely*
Bad Comment
<pre><code class="php">
//Return the number of the elements in this array
</code></pre>

Good Comment
<pre><code class="php">
// Count the elements in this array
</code></pre>

*Use Information-Dense Word*
Bad Comment
<pre><code class="php">
//find all the record  '100 a', '110b', '100c' 
</code></pre>

Good Comment
<pre><code class="php">
// find records like '100'
</code></pre>



## 5. Reorganizing your code

### 5.1. Extracting unrelated suproblems

* *Aggressively identify and extract unrelated subproblems.*

+ Look at a given function or block of code, and ask yourself, “What is the high-level goal of this code?”
+ For each line of code, ask, “Is it working directly to that goal? Or is it solving an unrelated subproblem needed to meet it?”
+ If enough lines are solving an unrelated subproblem, extract that code into a separate function.
[Vietsub]
+ Nghĩ lại về chức năng của hàm, tách ra các tác vụ không liên quan trực tiếp (level 2) tới chức năng
+ Mục đích chính của hàm là gì, chỉ tập trung vào mục đích đó thôi
+ Tạo ra các hàm chuyên biệt, chỉ thực hiện 1 việc duy nhất
+ Các hàm thực hiện các mục đích chung, được dùng lại nhiều lần

+ easier to develop, easier to test, and easier to understand.
+ IS THIS TOP-DOWN OR BOTTOM-UP PROGRAMMING? Do not care, bot type devides problem into smaller part.
Lợi ich:
+ Dễ đọc hàm, nắm được nhanh
+ Dễ dàng maitain, nâng cấp và tối ưu (chia để trị - câu chuyện bó đũa)

Example:

*Bad Code*
<pre><code class="php">
// Return which element of 'array' is closest to the given latitude/longitude.
// Models the Earth as a perfect sphere.
var findClosestLocation = function (lat, lng, array) {
      var closest;
      var closest_dist = Number.MAX_VALUE;
      for (var i = 0; i < array.length; i += 1) {
      // Convert both points to radians.
      var lat_rad = radians(lat);
      var lng_rad = radians(lng);
      var lat2_rad = radians(array[i].latitude);
      var lng2_rad = radians(array[i].longitude);
      // Use the "Spherical Law of Cosines" formula.
      var dist = Math.acos(Math.sin(lat_rad) * Math.sin(lat2_rad) +
      Math.cos(lat_rad) * Math.cos(lat2_rad) *
      Math.cos(lng2_rad - lng_rad));
      
      if (dist < closest_dist) {
           closest = array[i];
           closest_dist = dist;
      }
      
      return closest;
};
</code></pre>

*Good Code*
<pre><code class="php">
var spherical_distance = function (lat1, lng1, lat2, lng2) {
      var lat1_rad = radians(lat1);
      var lng1_rad = radians(lng1);
      var lat2_rad = radians(lat2);
      var lng2_rad = radians(lng2);
      // Use the "Spherical Law of Cosines" formula.
      return Math.acos(Math.sin(lat1_rad) * Math.sin(lat2_rad) +
      Math.cos(lat1_rad) * Math.cos(lat2_rad) *
      Math.cos(lng2_rad - lng1_rad));
};

var findClosestLocation = function (lat, lng, array) {
     var closest;
     var closest_dist = Number.MAX_VALUE;
     for (var i = 0; i < array.length; i += 1) {
         var dist = spherical_distance(lat, lng, array[i].latitude, array[i].longitude);
         
         if (dist < closest_dist) {
              closest = array[i];
              closest_dist = dist;
         }
     }
     return closest;
};
</code></pre>

### 5.2. One task at a time

Task can be a variety from a small to big problems. There are 2 way to make it clear:
+ Make a service or functions to do a specific task.
+ Re-organize code to display code does task at the same block
!http://i.imgur.com/zy02AfC.png! 

### 5.3. Turning Though into Code

+ Describe what code needs to do, in plain English, as you would to a colleague.
+ Pay attention to the key words and phrases used in this description.
+ Write your code to match this description.

Describing your program in plain English and using that description to help you write more natural code. ==> Simple but very powerful technique.
one college computer lab policy states that when a student needs help debugging his program, he first has to explain the problem to a dedicated teddy bear in the corner of the room. 
Surprisingly, just describing the problem aloud can often help the student figure out a solution. This technique is called “rubber ducking.”

### 5.4. Writing less code

* *Don’t Bother Implementing That Feature*

Dev thường estimate thiếu thời gian cho việc hoàn thành 1 task. Chúng ta thường không tính đến thời gian hoàn thiện, review, test và maitain code.
Tất cả các dòng code viết ra sẽ cần được test, review và maintain -> Tái sử dụng code, sử dụng thư viện và giảm bớt các tính năng k cần thiết là cách tốt nhất để tiết kiệm thời gian và công sức, đồng thời giúp cho code của bạn đễ đọc, hiểu.
"The most readable code is no code at all"

* *Question and Break Down Your Requirements*

Nghiên cứu kĩ vấn đề và giải bài toán 1 cách tối ưu. Thay vì tìm cách giải bài toán 1 cách tổng quát, việc này sẽ chiếm nhiều thời gian và làm cho chương trình của bạn bị phình to, phức tạp. Ta có thể giải bài toán 1 cách tối ưu bằng cách thu nhỏ vấn đề của bài toán 1 cách phù hợp.

(Ví dụ bài toán chuyển vị trí phần tử trong mảng - test ứng viên của Cường)
Cho 1 mảng A phần tử, hãy in ra giá trị của mảng đó sau khi thực hiện việc chuyển phần tử cuổi cùng của mảng lên đầu K lần.
+ General Solution: Run exchange position for K times:
+ Simple solution: Ta thấy rằng với mảng có A phần tử, nếu ta chuyển vị trí như vậy thì sau bội số của A lần, mảng đó sẽ quay lại vị trí như ban đầu. Như thế, để đơn giản hơn ta có thể thực hiện việc chuyển đổi số dư của K chia A lần. Lưu ý check các điều kiện biên, điều kiện đặc biệt của A, K)

* *Keeping Your Codebase Small*

Keep your codebase as small and lightweight as possible, even as your project grows
• Create as much generic “utility” code as possible to remove duplicated code.
• Remove unused code or useless features.
• Keep your project compartmentalized into disconnected subprojects.
• Generally, be conscious of the “weight” of your codebase. Keep it light and nimble.

* *Be familiar with library around you.*

Dev should know clearly how library can help to solve our problem. So that we can utilize without spending time programming.
-> Spending 15mins to read names/functions/modules in standard library.

* *Using Unix Tools Instead of Coding*

By using server command, we can track the code without writing real code. (Especially for catch log, error in server)

<<<Summary>>>

You can avoid writing new lines of code by:
* Eliminating nonessential features from your product and not overengineering
* Rethinking requirements to solve the easiest version of the problem that still gets the job done
* Staying familiar with standard libraries by periodically reading through their entire APIs

## 6. Make Tests Easy to Read and Maintain

* *The test is very long and full of unimportant details. You can describe what this test is doing in one sentence, so the test statement shouldn’t be much longer.*

* *Adding another test isn’t easy. You’d be tempted to copy/paste/modify, which would make the code even longer and full of duplication.*

* *The test failure messages aren’t very useful. If this test fails, it will just say Assertion failed, Make it give you enough information to debug it further.*

*Bad Code*
<pre><code class="php">
if ($output == $expected_output) {
    $logger->error('Have a Error');
}
</code></pre>

*Good Code*
<pre><code class="php">
if ($output == $expected_output) {
    $logger->error('GetExternalFbEntries Error on function getExtenalFbEntries Line 20');
}
</code></pre>

* *The test tries to test everything at once. It’s trying to test both the negative filtering and the sorting functionality. It would be more readable to break this into multiple tests.*

*Bad Code*
<pre><code class="php">
sortAndFilterTest("0, -0.1, 1, 4, -10",  "3, 2, 1");
</code></pre>

*Good Code*
<pre><code class="php">
sortAndFilterTest("2, 1, 3", "3, 2, 1"); // Basic sorting

sortAndFilterTest("0, -0.1, -10", "0"); // All values < 0 removed

sortAndFilterTest("1, -2, 1, -2", "1, 1"); // Duplicates not a problem

sortAndFilterTest("", ""); // Empty input OK
</code></pre>

* *Make the test inputs are simpler value.*

*Bad Code*

<pre><code class="php">
checkScoresBeforeAfter("-5, 1, 4, -99998.7, 3", "4, 3, 1");
</code></pre>

*Good Code*

<pre><code class="php">
sheckScoresBeforeAfter("1, 2, 3", "3, 2, 1");
</code></pre>

* *Make the test inputs are thoroughly exercised the code.*

* *It doesn’t test other extreme inputs, such as an empty input vector, a very large vector, or one with duplicate scores.*

* *Make the name is meaningless — the name should describe the function or situation*

*Bad Code*
<pre><code class="php">
class CpFlowServiceTest extends BaseTest {                                 
   public function Test1() {
       // being tested.
    }
}
</code></pre>

*Good Code*
<pre><code class="php">
class CpFlowServiceTest extends BaseTest {                                 
   public function testGetCampaignInfo() {
       // being tested.
    }
}
</code></pre>