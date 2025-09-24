Kalau Ephemeral state bersama setStatenya hanya berlaku di satu widget itu jadi perubahan state tidak mempengaruhi widget lain, sedangkan state di scoped_model bersifat public atau global (dapat diakses oleh banyak widget).

Datanya Ephemeral state disimpan langsung di dalama StatefulWidget, di kelas State, sementara datanya scoped_model disimpan di kelas "Model" yang terpisah. Selain dari pada itu, perubahan state dengan setState dilakukan dengan memanggil fungsi setState() yang akan membuat widgetnya rebuild, sedangkan scoped_model menggunakan notifyListeners() untuk mendeteksi dan memberitahu widget untuk rebuild secara otomatis.

Hal terakhir, intinya setState itu lebih sederhana tapi kurang efisien, melainkan scoped_model yang lebih kompleks tetapi lebih terstruktur dan efisien (lebih terbuka juga terhadap skalabilitas)
