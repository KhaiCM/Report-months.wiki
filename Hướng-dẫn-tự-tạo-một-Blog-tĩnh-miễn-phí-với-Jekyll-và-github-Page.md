Dạo ngần đây mình hay có thói quen lướt mạng đọc các bài blog về công nghệ khi rảnh rỗi và trong một lần lướt đó mình có vô tình đọc được một bài viết trển một blog, có rất nhiều bài hay ghi tác giả là anh Lead dự án mình đang làm, mình có hỏi a ý làm cái blog đó bằng công nghệ gì thì được a ấy chỉ là cái blog đó được a ấy làm bằng Jekyll. 

Sau đó mình có tìm hiểu thì thấy cách tạo blog bằng Jekyll này rất hay nên trong bài này mình muốn chia sẻ hướng dẫn cách tạo một blog miễn phí bằng Jekyll và Github Page. Với cách tạo Blog bằng Jekyll này sẽ giúp các bạn tạo ra một trang blog đơn  giản nhanh chóng, miễn phí, phục vụ nhu cầu lưu lại các thông tin  mà các bạn tìm hiểu được và chia sẻ nó với mọi người mà không cần phải mất tiền phí duy trì trang web đó vì nó được hỗ trợ bởi Github, chỉ cần bạn có một tài khoản github là được. Thôi không dài dòng nữa chúng ta sẽ đi vào tìm hiểu và xây dựng một trang blog cho bản thân nào =))

## Tìm hiểu Jekyll là gì, ưu điểm của nó

Jekyll là một phần mềm được viết trên Ruby giúp tạo ra các website tĩnh một cách nhanh chóng. Nói một cách chính xác thì nó là `text transformation engine` hay công cụ chuyển đổi text. Điều này nghĩa là nó có thể hiển thị các file HTML, Markdown ra trình duyệt mà không phải theo cách thông thường là ta cần phải biên dịch tất cả các file sang mã html rồi mới upload lên máy chủ lưu trữ. 

Đây là một công cụ không mạnh mẽ như WordPress, khá khó khăn trong lần đầu sử dụng nhưng lại có hiệu suất làm việc vượt trội hoàn toàn.

Vì là một website tĩnh nên mọi nội dung hiển thị lên sẽ phải lưu vào source code của blog mà không sử dụng database. Với cách làm này thì có thể giúp ngay cả những người không biết nhiều về công nghệ hay những lập trình viên không chuyên về Backend cũng có thể làm việc được một cách đơn giản. 

Điều quan trọng nữa là nó hoàn toàn miễn phí, vì được hỗ trợ bởi github, thông qua tên miền github.io tuy nhiên nó cũng hỗ trợ dùng tên miền mà bạn mong muốn.

## Chuẩn bị

Để có thể bắt đầu xây dựng một trang blog bằng Jekyll thì điều bắt buộc đầu tiên là bạn cần có một tài khoản Github, với DEVs thì hiển nhiên phải có để làm việc rồi, tuy nhiên nếu không phải DEVs thì bạn chỉ cần tạo một tài khoản trên trang [#Github](https://github.com/), tài khoản được tạo miễn phí bằng email. 

Các bạn nên tạo cái tên nào dễ nhớ hoặc hay hay một chút vì tên đó sau này sẽ trở thành tên miền để truy cập vào Blogs của mình, ví dụ tên github của mình là KhaiCM thì sau đó tên miền để truy cập vào Blogs của mình sẽ là [KhaiCM.github.io] 

Hiểu biết và dùng được ngôn ngữ Markdown vì đây là ngôn ngữ chủ yếu để làm việc với Jekyll, Đây là điều bắt buộc nhé, nếu bạn chưa biết dùng Markdown thì có thể học tại [www.markdowntutorial.com](https://www.markdowntutorial.com/), ngoài ra nếu muốn hướng dẫn bằng tiếng việt các bạn có thể gg, trên mạng rất nhiều tài liệu 

Có hiểu biết cơ bản về HTML, CSS, SASS thì tốt, nó sẽ giúp các bạn có thể tinh trỉnh lại giao diện của Blogs theo ý mình, nhưng không biết cũng không sao vì theo mình thì giao diện mặc định của Jekyll cũng không đến nỗi tệ lắm. 

## Bắt đầu tạo BLog nào

Jekyll hiện tại có hỗ trợ rất nhiều themes hay ho, các bạn nếu muốn tìm hiểu có thể truy cập vào [ jekyllthemes.org]( jekyllthemes.org), tuy nhiên Với các bạn mới làm quen với Jekyll thì nên sử dụng theme [Beautiful Jekyll](https://deanattali.com/beautiful-jekyll/) đây là theme rất cơ bản để có thể tạo blog với Jekyll, hiện tại mình cũng đang dùng theme này, nếu các bạn muốn tìm hiểu về source code của dự án này thì có thể truy cập vào Github [beautiful-jekyll](https://github.com/daattali/beautiful-jekyll) để đọc code 

Để bắt đầu thì chúng ta sẽ cần truy cập vào tài khoản github đã tạo sau đó truy cập vào mã nguồn của beautiful-jekyll mà mình đã nói ở trên [beautiful-jekyll](https://github.com/daattali/beautiful-jekyll.) sau đó click vào nút Fork ở góc trên cùng bên phải màn hình sau đó sẽ xuất hiện một hộp thoại bạn chỉ cần click vào nút refresh, lúc này dự án đã được Fork về github của bạn

Bạn quay lại trang chủ tài khoản github của mình và truy cập vào folder vừa được Fork, sau đó vào setting của dự án đổi tên dự án lại thành tên github của bạn với đuôi `.github.io`

sau đó bạn kéo xuống dưới phần Github Page, tại đây bạn sẽ thấy một thông báo ` Your site is published at https://khaicm.github.io/`, sau đó bạn truy cập vào trang như thông báo sẽ thấy một trang log hiện ra rồi đấy, nếu bạn truy cập vào mà thấy thông báo 404 thì cũng đừng lo vì có thể github chưa cập nhật kịp và bạn thì nhanh quá thôi :)).

Tuy nhiên đây mới chỉ là một trang với nội dung mẫu đã được xây dựng trước, công việc bây giờ là chúng ta cần chỉnh sửa lại nội dung để biến nó thành của bản thân mình. Nhưng trước tiên chúng ta cần nắm bắt được chức năng của các folder nhỏ có trong dự án đã, sau đây mình sẽ giải thích chức năng một số folder mà mình nắm được: 

- `includes`: Thư mục chứa các file được gọi đến để bổ sung cho các file khác.                
  Ví dụ `{% include file.ext %}` sẽ gọi đến `_include/file.ext` 
- `_layouts`: Các cấu trúc trang sử dụng trong các trang, các bài viết trên blog của bạn, đây là nơi chứa template cho các bài viết của bạn. Một bài viết muốn dùng layout thì chỉ cần bổ sung cú pháp `YAML Front Matter` vào là xong. Nội dung file để chèn vào template được định nghĩa trong thẻ liquid `{{ content }}`. 

- `_posts`: Đây là nơi chứa nội dung các bài post của bạn. Jekyll hiện tại chỉ hỗ trợ một định dạng tên duy nhất là `YEAR-MONTH-DAY-title.MARKUP`.

- `css, js`: Đây là nơi sẽ chứa các tập tin css, js tùy biến giao diện cho websitr của bạn 

- `_config.yml`: Đây là file cấu hình của Jekyll. trong này chứa các tùy trỉnh cho trang web của bạn. 

- `index.html`: Đây là trang chủ của website.

- `about.md`: Đây là trang giới thiệu bà bản thân.

# Edit lại file `_config.yml`

Theo như giới thiệu ban đầu thì đây là file cấu hình. Trong này có chứa các cấu hình như: Tên, Link avatar, link social, số bài viết trên một trang, mô tả trang, ngoài ra còn rất nhiều thứ khác nếu bạn muốn tìm hiểu thì có thể đọc trong các comment họ đã chú thích sẵn trong file rồi đó, các bạn chỉ cần click vào biểu tượng chiếc bút ở trên cùng của file bên phải và sửa sau đó để lưu lại các bạn tiến hành commit lại trên git để thử 

# Tiến hành xây dựng viết bài trong blog 

Bạn có thể tạo trang, viết bài bằng file Markdown, HTML, Maz Liquid templating, tuy nhiên có vài điểm cần lưu ý về cấu trúc: 

- Tên bài viết nên đặt theo kiểu yyyy-mm-dd-ten-bai-viet.md. - đặt tên file thì tháng trước ngày sau, ghi nhầm là post không hiện ra được.
 Ví dụ : 2020-03-23-huong-dan-xay-dung-website-voi-jekyll.md

- Đầu mỗi file bài viết (trang) sẽ có các mã YAML chứa thông tin bài viết (trang) đó. Mã này được viết giữa hai dòng chứa ba gạch nối (-).
```
---
<mã YAML>
---
```

với file có nội dung 

```
---
layout: post
title:  "Hướng dẫn tạo website cá nhân với Jekyll và Github Page"
---
```
Để tập tin của bạn được Jekyll biên dịch, nó bắt buộc phải có phần khởi đầu như trên. Mặc định Jekyll sẽ kiểm tra tất cả các file bạn ghi ra. Nếu bạn không cho nó khởi đầu như trên, nó sẽ được copy/paste nguyên si vào trong thư mục `_site`. Đây là trường hợp với các file `CSV`, `HTML` (không có thẻ liquid), `CSS`, `Javascript` thuần. Trong trường hợp bạn bổ sung cho nó `YAML Front Matter`, Jekyll sẽ biên dịch nó. `SASS`, `SCSS` sẽ được biên dịch ra `CSS`, `CofeeScript` sẽ được biên dịch ra `Javascript`, markdown, các thẻ liquid trong file HTML sẽ được biên dịch ra HTML thuần. Các tham số ghi ở đầu sẽ được hiểu như các tham số setting, biến cho việc biên dịch. (Bạn có thể thấy hơi phiền phức khi chèn 2 dòng vô nghĩa lên trên đầu các file `SASS`, `SCSS`, `CoffeeScript` chỉ để Jekyll hiểu và biên dịch nó. Tuy nhiên đây là luật của Jekyll, không thể làm trái được.)

Một số mã YAML mà theme Beautiful Jekyll hỗ trợ:

|Parameter| Mô tả|
|:------|:-----------------------|
|`title`|Tiêu đề trang / bài viết|
|`subtitle`|Tiêu đề phụ (hiện dưới tiêu đề chính)|
|`bigimg`|Nhúng ảnh to đầu trang / bài viết. Bạn có thể đưa link một ảnh hoặc một danh sách|
|`comments`|Để thêm chức năng comment (sử dụng disqus) bạn có thể dùng comments: true|
|`show-avatar`|	Ẩn/Hiện hình avartar trong trang / bài viết bất kì|
|`share-img`|Cung cấp link tới ảnh bạn muốn hiện khi bài viết được share trên Facebook, Twitter.|
|`social-share`|Bật/Tắt hàng nút share của các bài viết|
|`layout`|Cấu trúc trang. Bạn có thể sử dụng page cho trang, post cho bài viết.|
|`js`|Danh sách các file js local (trong cùng repository Github) (vd. /js/mypage.js)|
|`ext-js`|Danh sách các file js nhúng từ ngoài|
|`css`|Danh sách các file css local (trong cùng repository Github)|
|`ex-css`|Danh sách các file css nhúng từ ngoài|
|`googlefonts`|	Danh sách Google Fonts được sử dụng (vd. ["Roboto"])|

Nếu các bạn chưa tự tin tạo một bải mới thì có thể sửa một bài bất kì trong các bài viết có sẵn để test các cứ pháp trước, nhớ commit lại để github update 

Tiếp theo là phần mà mình chưa có điều kiện thử nhưng có tìm hiểu kĩ và hỏi nhiều người thì thấy đúng nên có note lại để sau có thể sử dụng 

## Trỏ tên miền

Để trỏ tên miền bạn cần làm 2 việc: tạo CNAME file ở repo và set DNS trong trang quản trị tên miền

ví dụ nếu bạn có một tên miền là cuibap.xyz(đây là tên miền blog của thầy mình =))) thì bạn có thể điền tên miền đó vào file CNAME, không cần www hay http

## DNS<br>
Đừng nhập vào chỗ NS mà phải là DNS
Tạo 4 bản ghi (record) DNS như sau:
![alt](https://s3-ap-southeast-1.amazonaws.com/kipalog.com/4ms95tylwm_image.png)

|Host record||Type|Value|
|@|A|185.199.108.153|
|@|A|185.199.108.153|
|@|A|185.199.108.153|
|@|A|185.199.108.153|
|www|CNAME|yourname.github.io|

## Một số link mà bạn cần quan tâm để có thể làm việc với Jekyll

- trang chủ của theme [Beautiful Jekyll](https://deanattali.com/beautiful-jekyll/)
- trang chủ của Jekyll: [https://jekyllrb.com](https://jekyllrb.com/)
- Github Page: [https://jekyllrb.com](https://jekyllrb.com/)

Trên đây là hướng dẫn hết sức cơ bản về việc sử dụng Jekyll và theme Beautiful Jekyll để tạo website. nó đơn giản với tất cả mọi người để có thể tự tạo cho mình một nơi để có thể tự mình viết bài, Note lại những điều hay ho mà mình tìm hiểu được và cũng có thể Share được với mọi người một cách nhanh chóng. Hẹn gặp lại các bạn trong bài viết tiếp theo nhé!
 