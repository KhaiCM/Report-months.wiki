## Khái Quát về quy trình phát triển phần mềm
Trong một chu trình làm việc của phần mềm là một nhóm các sự kiện hoặc công việc được kết nối với nhau theo một chuỗi. Nhưng nó phức tạp hơn một chút vì mỗi giai đoạn sẽ phụ thuộc vào đầu ra của giai đoạn trước. Nếu đầu ra của bất kỳ giai đoạn nào thất bại, giai đoạn tiếp theo cũng sẽ thất bại. 

CI /CD cũng tương tự như vậy nhưng nó nhanh và tự động hóa: Bắt đầu xây dựng mã, thử nghiệm tự động và triển khai tự động đến môi trường dàn dựng hoặc sản phẩm. Đó là một đường truyền phức tạp, nhưng cực kỳ nhanh.
## Tìm hiểu về CI
Continuous Integration – CI được hiểu là « tích hợp liên tục » là quá trình cho phép các nhà phát triển phần mềm tích hợp các code mới vào repo ban đầu. Đồng thời chia sẻ chúng trong suốt quá trình làm việc. Cùng với đó, CI tự động hóa cũng cho phép phát hiện bất kỳ lỗi ở bất kì giai đoạn đầu nào để commit các vấn đề được giải quyết ngay lập tức khi nó xảy ra.
Khi code mới được hợp nhất với kho lưu trữ hiện có, một bản dựng mới được kích hoạt. Khi quá trình xây dựng hoàn tất, các lần chạy thử sẽ tự động được thực hiện đối với bản dựng để đảm bảo không có gì bị hỏng. 
Sự tích hợp mã này xảy ra liên tục (do đó C trong CI). Bản dựng này tự động xác minh mã mỗi khi nhà phát triển kiểm tra các thay đổi của họ vào kho lưu trữ kiểm soát phiên bản. Do đó, các nhóm phát triển có thể phát hiện sớm các vấn đề.
Mục tiêu của CI là Thiết lập một cách nhất quán và tự động để xây dựng, đóng gói và kiểm tra các ứng dụng, dẫn đến chất lượng phần mềm tốt hơn. Đồng tác giả của Tích hợp liên tục: Cải thiện chất lượng phần mềm và giảm rủi ro ông Paul Duvall lưu ý rằng thực tiễn tốt nhất của CI bao gồm:
- code thường xuyên được commit
- Phân loại kiểm tra dev
- Một máy tích hợp chuyên dụng 
- Cơ chế phản hồi liên tục
- Xây dựng những giàn dựng
Tích hợp liên tục là phần đầu tiên của CI / CD, một thực tiễn cho phép các nhóm phát triển ứng dụng phát hành các thay đổi mã gia tăng để sản xuất nhanh chóng và thường xuyên. Tích hợp liên tục (CI) giúp các nhà phát triển phần mềm hợp nhất các thay đổi mã của họ lại trở thành một nhánh chung được chia sẻ hoặc bổ sung thường xuyên hơn, đôi khi là bổ sung hàng ngày. 
CI giúp đảm bảo rằng mỗi khi thực hiện tích hợp, các trường hợp kiểm tra thử nghiệp được xác định trước sẽ được thực thi để đảm bảo mã đó không pháp vỡ hệ thống hoặc môi trường trường hiện có.
## Tìm hiểu về CD
Lấy ý tưởng từ những nhà phân phối, nhà vận chuyển giao nhận, CD viết đầy đủ là Continuous Delivery được hiểu là “triển khai quá trình liên tục”. CD là một cách tiếp cận công nghệ phần mềm dựa trên việc sản xuất phần mềm theo chu kỳ ngắn, điều này giúp các nhà phát hành dễ dàng kiểm soát, xây dựng, kiểm tra thường xuyên. 
Đồng thời cũng giảm thiểu được chi phí và rủi ro khi có những thay đổi xảy ra. CD được xem là phần mở rộng của CI, việc thường xuyên trao đổi mã giúp đảm bảo chất lượng (QA) và vận hành thử nghiệm.
Triển khai liên tục (CD) là quá trình triển khai nơi bạn cung cấp phần mềm theo cách tăng liên tục và triển khai thường xuyên. Ở đây, việc triển khai có thể ở bất kỳ môi trường nào theo cách tự động (DTAP - Phát triển, Thử nghiệm, Chấp nhận hoặc Sản xuất).
Continuous Delivery xảy ra vào cuối chu kỳ CI và chịu trách nhiệm phân phối tự động mã tích hợp từ giai đoạn phát triển đến giai đoạn sản xuất. CD không chỉ được giao nhiệm vụ tự động gửi mã tích hợp, mà còn đảm bảo mã được gửi không có lỗi hoặc chậm trễ.  
Phân phối liên tục giúp các nhà phát triển hợp nhất mã mới vào nhánh chính với mức độ nhất quán cao. Phần CD của chu trình cũng chịu trách nhiệm kiểm tra chất lượng mã và thực hiện kiểm tra để đảm bảo bản dựng chức năng có thể được phát hành vào môi trường sản xuất.
CD chính là giai đoạn cuối cùng của của đường truyền CI/CD hoàn thành và được triển khai liên tục. Là một phần mở rộng của phân phối liên tục và tự động hóa, việc phát hành các bản dựng đã sẵn sàng làm việc vào kho lưu trữ mã một các liên tục giúp ứng dụng làm việc hoàn hảo hơn. 
Do quá trình thực hiện đã diễn ra tự động hóa trong quá trình trước, việc triển khai trong quá trình tiếp theo này cũng diễn ra một cách tự động cũng như phụ thuộc rất nhiều vào CI nếu tự động hóa được thiết kế tốt.
## Lợi ích của CI/CD
- Tốc độ triển khai nhanh hơn
- Kiểm tra và phân tích nhanh hơn
- Tăng độ bao phủ code
- Tư động triển khai code
- Thời gian giải quyết nhanh hơn
- Nhiều công cụ hỗ trợ