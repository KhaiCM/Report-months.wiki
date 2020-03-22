Dạo ngần đây mình hay có thói quen lướt mạng đọc các bài blog về công nghệ khi rảnh rỗi rất nhiều, và trong một lần lướt đó mình có vô tình đọc được một bài viết trển một blog có rất nhiều bài hay ghi tác giả là anh Lead dự án mình đang làm, mình có hỏi a ý làm cái blog bằng công nghệ gì thì được a ấy chỉ có là cái blog đó được a ấy làm bằng Jekyll. Sau đó mình có tìm hiểu thì thấy cách tạo blog bằng Jekyll này rất hay nên trong bài này mình muốn chia sẻ hướng dẫn cách tạo một blog miễn phí bằng Jekyll và Github Page. Với cách tạo Blog bằng Jekyll này sẽ giúp các bạn tạo ra một trang blog đơn  giản nhanh chóng, miễn phí, phục vụ nhu cầu lưu lại các thông tin  mà các bạn tìm hiểu được và chia sẻ nó với mọi người mà không cần phải mất tiền phí duy trì trang web đó vì nó được hỗ trọ bởi Github, chỉ cần bạn có một tài khoản github là được. Thôi không dài dòng nữa chúng ta sẽ đi vào tìm hiểu và xây dựng một trang blog cho bản thân nào =))

## Tìm hiểu Jekyll là gì, ưu điểm của nó

Jekyll là một phần mềm được viết trên Ruby giúp tạo ra các website tĩnh một cách nhanh chóng. Nói một cách chính xác thì nó là `text transformation engine` hay công cụ chuyển đổi text. Điều này nghĩa là nó có thể hiển thị các file HTML, Markdown ra trình duyệt mà không phải theo cách thông thường là ta cần phải biên dịch tất cả các file sang mã html rồi mới upload lên máy chủ lưu trữ. Đây là một công cụ không mạnh mẽ như WordPress, khá khó khăn trong lần đầu sử dụng nhưng lại có hiệu suất làm việc vượt trội hoàn toàn.

Vì là một website tĩnh nên mọi nội dung hiển thị lên sẽ phải lưu vào source code của blog mà không sử dụng database. Với cách làm này thì có thể giúp ngay cả những người không biết nhiều về công nghệ hay những lập trình viên không chuyên về Backend cũng có thể làm việc được một cách đơn giản. 
Điều quan trọng nữa là nó hoàn toàn miễn phí, vì được hỗ trợ bởi github, thông qua tên miền github.io tuy nhiên nó cũng hỗ trợ dùng tên miền mà bạn mong muốn.

## Chuẩn bị

Để có thể bắt đầu xây dựng một trang blog bằng Jekyll thì điều bắt buộc đầu tiên là bạn cần có một tài khoản Github, với DEVs thì hiển nhiên phải có để làm việc rồi tuy nhiên nếu không phải DEVs thì bạn cần phải tạo một tài khoản trên trang [#Github](https://github.com/). Các bạn nên tạo cái tên nào dễ nhớ hoặc hay hay một chút vì tên đó sau này sẽ trở thành tên miền để truy cập vào Blogs của mình, ví dụ tên github của mình là KhaiCM thì sau đó tên miền để truy cập vào Blogs của mình sẽ là [KhaiCM.github.io] 

Hiểu biết và dùng được ngôn ngữ Markdown vì đây là ngôn ngữ chủ yếu để làm việc với Jekyll, Đây là điều bắt buộc nhé, nếu bạn chưa biết dùng Markdown thì có thể học tại [www.markdowntutorial.com](https://www.markdowntutorial.com/), ngoài ra nếu muốn hướng dẫn bằng tiếng việt các bạn có thể gg, trên mạng rất nhiều tài liệu 

Có hiểu biết cơ bản về HTML, CSS, SASS thì tốt, nó sẽ giúp các bạn có thể tinh trỉnh lại giao diện của Blogs theo ý mình, nhưng không biết cũng không sao vì theo mình thì giao diện mặc định của Jekyll cũng không đến nỗi tệ lắm. 

## Bắt đầu tạo BLog nào

Jekyll hiện tại có hỗ trợ rất nhiều themes hay ho, các bạn nếu muốn tìm hiểu có thể truy cập vào [ jekyllthemes.org]( jekyllthemes.org), tuy nhiên Với các bạn mới làm quen với Jekyll thì nên sử dụng theme [Beautiful Jekyll](https://deanattali.com/beautiful-jekyll/) đây là theme rất cơ bản để có thể tạo blog với Jekyll, hiện tại mình cũng đang dùng theme này, nếu các bạn muốn tìm hiểu về source code của dự án này thì có thể truy cập vào Github [beautiful-jekyll](https://github.com/daattali/beautiful-jekyll) để đọc code 

Để bắt đầu thì chúng ta sẽ cần truy cập vào tài khoản github đã tạo sau đó truy cập vào mã nguồn của beautiful-jekyll mà mình đã nói ở trên [beautiful-jekyll](https://github.com/daattali/beautiful-jekyll.) sau đó click vào nút Fork ở góc trên cùng bên phải màn hình sau đó sẽ xuất hiện một hộp thoại bạn chỉ cần click vào nút refresh, lúc này dự án đã được Fork về github của bạn, bạn quay lại trang chủ tài khoản github của mình và truy cập vào folder vừa được Fork, 