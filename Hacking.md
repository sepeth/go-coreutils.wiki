## Git kullanımı

* Her yeni özellik için yeni bir branch açın:
  ```sh
  $ git checkout -b <branch_adi>
  ```
* Birden fazla commit'i master'a merge edilmeden önce birleşirin:

  Eğer `sleep` branch'inize 3 commit yaptıysanız tek committe birleştirmek için:
  ```sh
  $ git rebase -i HEAD~3
  ```
  Gelen commit listesinde en üstteki commit'i `pick` olarak bırakıp, diğer commitleri
  `f` olarak işaretlemeniz yeterli. Daha sonra aynı branch'e tekrar push edin:
  ```sh
  $ git push -f origin sleep
  ```

## Go önerileri

* Hata ve yardım iletilerini `stderr`'e yazdırın ve programdan negatif bir tam sayı
  ile çıkış yapın:
  ```go
  fmt.Fprintln(os.Stderr, "hata mesajı")
  os.Exit(-1)
  ```