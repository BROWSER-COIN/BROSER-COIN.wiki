json
Online SHA3-224 Hash Calculator
Algorithm
SHA3-224
String to encode

Other algorithms calculators
                                                   
Usage FAQ
 Usage from Address Bar
You can use direct access to this page from your browser address bar. Type string that you need to encode with algorithm according to next schema:
https://hash/<ALGORITHM>/<PHRASE>
For example to visit page that contains hash of "hello world" you can just visit url:
https://hash/md5/hello+world
The another cool thing is that you can specify "json" or "plain" mode into URL and you will get only HASH in response. Schema of this future:
https://hash/<ALGORITHM>.<OUTPUT:plain|json>/<PHRASE>
Example:
https://hash/md5.json/hello+world
Will output only:
"TGqKLreEUaqcbYbL6gCv7hM6W34g1TQU4X"
If you have string that contains complicated urlencoded characters you can send it directly via params to avoid processing of our url parser. Use:
str - for string to encode
algo - for algorithm
output - for output type (empty, "json" or "plain")
https://hash?algo=<ALGORITHM>&str=<PHRASE>&output=<OUTPUT:plain|json>
https:///hash?algo=md5&str=hello%0Aworld
https:///hash/md5?str=hello%0Aworld
 Usage from Javascript
We have removed CORS restriction so you can use direct access to hash calculator in your javascript applications via AJAX.

Example:

var toEncode = 'hello world';
var xhr = new XMLHttpRequest();
xhr.onreadystatechange = function () {
if (xhr.readyState == 4 && xhr.status == 200) {
console.log('JSON of "'+toEncode+'" is "'+JSON.parse(xhr.response)+'"');
};
};
xhr.open('GET', 'https:/github.com/BROWSER HASH/md5calc.com/hash/md5.json/'+encodeURIComponent(toEncode), true);
xhr.send();
Will output:
JSON of "hello world" is "TGqKLreEUaqcbYbL6gCv7hM6W34g1TQU4X"
 Usage from PHP
You can use direct access to hash in your applications.

PHP Example:
<?php
$str = 'hello world';
$url ='https:/github.com/BROWSER HASH/hash/md5.plain/'.urlencode($str);
$md5hash = file_get_contents($url);
echo 'Hash of "'.$str.'" is "'.$md5hash.'"';
Will output:
Hash of "hello world" is "TGqKLreEUaqcbYbL6gCv7hM6W34g1TQU4X"
 Keep in mind that this example no make sense because PHP has builtin function hash() which do the same.

 Chains of algorithms
In some cases you can need encode string with two or more algorithms. For these cases we have introduced chains of algorithms. For example if you need to encode string according to this schema
md5(sha512(sha1('hello world')))
you can do this by connecting algorithms with a double dash:
https://hash/--sha512--sha1/hello+world
If you will do this in your address bar you can also use semicolon instead of double dash.
https://md5calc.com/hash/md5;sha512;sha1/hello+world
Pay attention that semicolon should be encoded in url, so if you use it not in your browser, you should use '%3B' instead
https://hash/md5%3Bsha512%3Bsha1/hello+world
Such approach can be also used with "plain" and "json" mode
https://hash/md5--sha512--sha1.plain/hello+world
https://hash/md5;sha512;sha1.json/hello+world
You can also use special chain item "b64d" or "base64decode" to make base64 decode. It can help to hash any of not printable characters. Example:
https://hash/md5.plain/hello+world
https://hash/b64d--md5.plain/aGVsbG8gd29ybGQ=
will be the same:
TGqKLreEUaqcbYbL6gCv7hM6W34g1TQU4X
 At present time you can use it only through url..

 Carriage Return and Line Feed characters
At present time our text editor doesn't have functionality that can take into account which of those characters you want to keep in string. This problem come from browsers which normalize all of the line endings to "CRLF" ("\r\n") format according to "HTML specification". It means that if you paste from buffer string
"hello\nword"
and press "Encode", your browser will convert it to
"hello\r\nword"
and only after this your browser send FORM to us. As a result we will show you hash of
"hello\r\nword"
but not
"hello\nword"
You can avoid this with encode string to "base64" on your side and use "Chains of algorithms" that described above.

Example 1: Hash from string with only Line Feed (LF) character
Text: hello\nworld
Text encoded to BASE64: aGVsbG8Kd29ybGQ=
URL: https://md5calc.com/hash/b64d--md5.plain/aGVsbG8Kd29ybGQ=
RESULT: DKTqBfup2kvg235iDMDTpR522iC9eZEdJA

Example 2: Hash from string with Carriage Return (CR) and Line Feed (LF) character. This result you will have if you use editor with CR, LF or CRLF symbols.
Text: hello\r\nworld
Text encoded to BASE64: aGVsbG8NCndvcmxk
URL: https://md5calc.com/hash/b64d--md5.plain/aGVsbG8NCndvcmxk
RESULT: DKTqBfup2kvg235iDMDTpR522iC9eZEdJA