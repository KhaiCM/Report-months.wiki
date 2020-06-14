# TÌm hiểu Sự khác biệt giữa lệnh apt và apt get trong ubuntu

Một trong những tính năng mới đáng chú ý của Ubuntu 16.04 là 'giới thiệu' lệnh apt . Thực tế là phiên bản ổn định đầu tiên của apt đã được phát hành vào năm 2014 nhưng mọi người bắt đầu chú ý đến nó vào năm 2016 với việc phát hành Ubuntu 16.04.

Nó trở nên phổ biến để xem apt install packagethay vì thông thường apt-get install package. Cuối cùng, nhiều bản phân phối khác theo bước chân của Ubuntu và bắt đầu khuyến khích người dùng sử dụng apt thay vì apt-get.

Bạn có thể tự hỏi sự khác biệt giữa apt-get và apt là gì? Và nếu chúng có cấu trúc lệnh tương tự, thì cần gì cho lệnh apt mới? Bạn cũng có thể nghĩ nếu apt tốt hơn apt-get? Bạn nên sử dụng lệnh apt mới hay gắn bó với các lệnh apt-get cũ tốt ?

![image](https://user-images.githubusercontent.com/38154249/83959384-99682c00-a8a6-11ea-93b5-1635f3e5e320.png)

Tại sao apt được giới thiệu ở nơi đầu tiên?

Debian , mẹ Linux của các bản phân phối như Ubuntu, Linux Mint, HĐH cơ bản, v.v., có một hệ thống đóng gói mạnh mẽ và mọi thành phần và ứng dụng được tích hợp vào một gói được cài đặt trên hệ thống của bạn. Debian sử dụng một bộ công cụ gọi là Advanced Packaging Tool (APT) (APT) để quản lý hệ thống đóng gói này. Đừng nhầm lẫn với lệnh apt, nó không giống nhau.