### Elasticsearch là một search engine (công cụ tìm kiếm) rất mạnh mẽ.
### Các khái niệm cơ bản trong elastic search
### database ( mongoDB ) == database ( mysql ) == index ( elastic search ) 
### collection ( mongoDB ) == table ( mysql ) == type ( elastic search ) 
### document ( mongoDB ) == row ( mysql ) == document ( elastic search )
###  Elasticsearch cũng có thể coi là một document oriented database, nó chứa dữ liệu giống như một database và thực hiện tìm kiếm trên những dữ liệu đó.

### Đại khái là thay vì bạn tìm kiếm trên file, trên các database như MySQL, Oracle, MongoDB… thì bạn chuyển dữ liệu đó sang Elasticsearch và thực hiện tìm kiếm trên Elasticsearch sẽ mang lại hiệu quả rất lớn, đặc biệt là trong những trường hợp dữ liệu lớn.
### Elasticsearch được viết bằng ngôn ngữ lập trình Java.
### Elasticsearch hoạt động như một cloud server theo cơ chế RestFUL, tức là bạn có thể thêm/sửa/xóa/tìm kiếm dữ liệu trên ### Elasticsearch với các api http (POST,PUT,DELETE,GET) như gửi request tới một service vậy.
### Tất cả dữ liệu được lưu vào Elasticsearch đều được đánh index (đánh chỉ mục), đây là lý do tại sao hiệu năng tìm kiếm của Elasticsearch rất cao.

### Việc đánh index của Elasticsearch khá giống với MongoDB tuy nhiên đó đánh index một cách chi tiết hơn, ví dụ bạn có 1 đoạn text ‘tran van b’ khi đánh index trong MongoDB nó sẽ tách ra làm 3 từ là [‘tran’, ‘van’, ‘b’] nếu bạn search từ ‘a’ thì nó sẽ không tìm thấy. Ngược lại Elasticsearch vẫn tìm thấy trong trường hợp này.
### Chính nhờ cơ chế đánh index và lưu dữ liệu dạng document oriented nên Elasticsearch rất thích hợp trong các trường hợp:

### Tìm kiếm text thông thường, query like, sử dụng cho trương hợp autocomplete
### Tìm kiếm text và dữ liệu có cấu trúc
### Tổng hợp dữ liệu
### Tìm kiếm theo tọa độ
### Tìm kiếm với big data.
### Các dữ liệu tổng hợp, dữ liệu được người dùng tải lên sẽ lưu vào database sau đấy đồng bộ hóa sang Elasticsearch.

### Khi người dùng tìm kiếm thì sẽ tìm kiếm trên Elasticsearch, tốc độ vừa nhanh, vừa giảm tải cho database.