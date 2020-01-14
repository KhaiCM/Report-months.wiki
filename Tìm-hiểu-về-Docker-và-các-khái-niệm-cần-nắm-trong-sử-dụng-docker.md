Trong quá trình tìm hiểu về CI và CD, tại bài viết trước tôi đã trình bày về phần 1 tìm hiểu về các khái niệm cơ bản trong CI, CD trước khi đi vào setup CI, CD sử dụng CI Circle vào trong project Laravel cụ thể. Theo yêu cầu để setup được Circle thì cần sử dụng Docker, nên trong bài viết này tôi sẽ trình bày về docker để có thể nắm bắt được các khái niệm và cách dụng từ đó có thể bắt tay vào setup được Circle CI cho project Laravel.
 ## Docker là gì ?
`Docker là một dự án mã nguồn mở giúp tự động triển khai các ứng dụng Linux và Windows vào trong các container ảo hóa. Docker cung cấp một lớp trừu tượng và tự động ảo hóa dựa trên LinuxDocker là một dự án mã nguồn mở giúp tự động triển khai các ứng dụng Linux và Windows vào trong các container ảo hóa. Docker cung cấp một lớp trừu tượng và tự động ảo hóa dựa trên Linux`
## Vậy lợi ích của Docker là gì

1. Docker cho các bạn 1 môi trường mục tiêu cụ thể, ví dụ các bạn cần môi trường Ubuntu, có PHP 7.2 có NodeJS 8.0, có mysql 5.2. Docker sẽ giúp bạn có được điều đó.

2. Môi trường trong Docker độc lập so với môi trường gốc: Docker sẽ tạo ra cho các bạn môi trường "ảo" trong đó các bạn có thể chạy project của mình, bất kể hệ điều hành gốc của các bạn có là gì. Do đó, kể cả bạn ở Win hay Mac thì vẫn có thể chạy project dưới môi trường Ubuntu hay bất cứ môi trường nào (mà hiện tại Docker support) bạn cần.

3. Vì mỗi project chúng ta có thể setup ở một môi trường riêng, nên các project sẽ không bị xung đột, chia sẻ tài nguyên lằng nhằng (nếu như ta không muốn). Từ đó giảm thiểu tối đa sự phụ thuộc lẫn nhau, cài đặt, thêm bớt sửa xóa các thư viện, cấu hình cũng sẽ không bị ảnh hưởng tới các project khác.

4. Một môi trường Docker sau khi được định nghĩa nó sẽ là "bất biến". Bạn có thể setup ở bất kì đâu bất kì máy nào với môi trường giống hệt bạn đã định nghĩa.

5. Docker có thể giúp tự động Heal (tự hồi phục, khởi động lại) nếu trong trường hợp có lỗi.
## Sự khác nhau giữa Docker và máy ảo

Nếu chỉ nói đến định nghĩa thì có thể sẽ nhầm lẫn giữa docker và máy ảo, nhưng sét về bản chất thì thực sự đây là thứ hoàn toàn khác nhau 
Máy ảo về bản chất là tạo ra một môi trường riêng biệt trong máy tính của chúng ta, khi tạo máy ảo chúng ta cần phải thiết lập phần cứng nhất định cho nó. Đây là một trong những trở ngại của máy ảo vì nó kéo theo sự nặng nề, tốn tài nguyên khi không cần sử dụng đến. 

Với Docker thì nó đã giải quyết được những khó khăn đó, docker sẽ tạo một môi trường ảo trong môi trường gốc và nó sẽ không phải yêu cầu một nguồn tài nguyên cứng từ trong máy giúp tránh lãng phí.

## Các dịch vụ tiêu biểu đang sử dụng docker

Nhờ các lợi ích to lớn mà docker mang lại khiến nó đang được rất nhiều nền tảng sử dụng, tiêu biểu có thể kể đến

* CI/CD: Đây là dịch vụ chó phép kiểm tra, tích hợp, deploy code lên server một cách nhanh chóng. Trong bài tiếp theo mình sẽ sử dụng docker để setup Circle CI vào project Laravel
 
* Kubernetes: Tool để quản lý các project chạy bằng Docker, tự động Heal khi có lỗi, tự động scale, tự động deploy
ngoài ra còn rất nhiều dịch vụ khác, mọi người có thể `search google` để tìm hiểu thêm.

## Các khái niệm quan trọng trong docker
Để có thể bắt tay vào sử dụng được docker chúng ta cần phải nắm bắt được các khái niệm từ cơ bản trong đó

## Image

Image là 1 trong những đơn vị cơ bản nhất trong Docker. 1 Image sẽ định nghĩa cho 1 môi trường và những thứ có trong môi trường đó. Ứng dụng của ta muốn chạy được thì cần phải có Image

## Container

Một Container là 1 thực thể của Image. Cách hiểu đơn giản nhất đó là: Image xem như 1 class, còn Container xem như 1 Object được khởi tạo từ class đó.

Từ một Image ta có thể khởi tạo cả chục, trăm container.Mỗi project có thể chứa 1 hoặc nhiều container được tạo ra từ 1 hoặc nhiều image. Ví dụ, ta có project PHP:

* Môi trường Ubuntu -> cần có image Ubuntu 16.04
* Có thêm php -> cần có image php7.2

Do đó khi chạy project trên ta sẽ cần tạo 2 container: 1 là container Ubuntu, 1 container PHP7.2

## Port

Vì môi trường trong Docker độc lập hoàn toàn so với môi trường gốc. Nên để có thể sử dụng được ứng dụng chạy trong Docker thì ta cần mở port từ Docker để bên ngoài có thể gọi vào được. Tức là ta sẽ mở 1 port ở hệ điều hành gốc, sau đó điều hướng tới port được ở trong Docker. Như thế ta mới có thể gọi đến ứng dụng chạy trong Docker được

## Volume

Vì môi trường Docker độc lập nên hệ thống file của ứng dụng chạy trong Docker cũng độc lập, mà thực tế thì hầu như ta luôn cần lưu lại file: lưu trữ DB, lưu trữ log, ảnh,... Do đó để môi trường gốc truy cập được vào file system của ứng dụng chạy trong Docker thì ta cần tới Volume

Dùng Volume để môi trường gốc có thể nói cho Docker biết rằng: nếu anh có sinh ra file log mới thì anh nhớ lưu cho anh xong thì nhớ tạo 1 "hình chiếu" của file log cho tôi nhé, khi tôi sửa/xóa ở bên tôi (bên ngoài), hoặc anh sửa/xóa ở bên anh thì file log đó đều phải mất ở cả 2 môi trường (gọi đúng thuật ngữ thì là mount từ môi trường ngoài vào trong Docker)

## ADD 

Dùng để copy các file, folder vào trong filesystem của image

## MAINTAINER

Một optinal dùng để đặt tên cho tác giả của Dockerfile mà bạn đang viết

## RUN

Dùng để thực thi một câu lệnh nào đó trong quá trình build image 

## CMD
Để thực thi một câu lệnh nào đó trong quá trình bật container

Mỗi Dockerfile chỉ có một câu lệnh CMD, nếu như có nhiều hơn một câu lệnh CMD thì chỉ có một câu lệnh CMD cuối cùng được thực thi. 
CÓ một câu hỏi đặt ra là nếu muốn khởi động nhiều ứng dụng khi start container thì làm thế nào ? câu trả lời đó là sử dụng ENTRYPOINT

## ENDTRYPOINT

DÙng để thực thi một số câu lệnh tỏng quá trình start container, những câu lệnh này sẽ được viết trong file `.sh`

## COPY 

Dùng để copy các file, folder vào trong filesystem của container

## ENV

Dùng để đặt biến môi trường và sử dụng trong quá trình build Image

## EXPOSE

Dùng để chỉ định các port mà container dùng khi chạy

## FORM

CÓ thể hiểu đây là trung tâm mà ta sẽ sử dụng nó làm base cho các action phía sau. Một Dockerfile hợp lệ phải bắt đầu bằng lệnh FORM. 

## USER 

Thiết lập user và tùy chọn nhóm user để sử dụng khi chạy image với RUN, CMD, ENTRYPOINT

## WORKDIR

Thiết lập thư mục làm việc cho các lệnh RUN, CMD, ENTRYPOINT. Nếu WORKDIR không tồn tại, nó sẽ được tạo ngay cả khi nó không được sử dụng trong bất kì Dockerfile nào 

## Kết luận

Qua bài viết này mình đã giới thiệu về khái niệm docker, lợi ích của docker mang lại, các lệnh cơ bản để xây dựng trong Dockerfile

Trong bài sau mình sẽ thực hành tạo một Dockerfile để build cho project Laravel 
