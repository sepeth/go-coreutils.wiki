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
* Commit mesajını aşağıdaki gibi bir formatta yazın:
  ```
  Add <command_name> command.
  ```
* Eğer commit mesajını değiştirmek istiyorsanız, rebase esnasında ilk commit'i `r`
  olarak seçebilir ya da son commit'in mesajını değiştirmek istiyorsanız aşağıdaki
  komutu kullanabilirsiniz:
  ```sh
  $ git commit --amend
  ```

## Go önerileri

* Hata ve yardım iletilerini `stderr`'e yazdırın:
  ```go
  fmt.Fprintln(os.Stderr, "hata mesajı")
  ```

* Hata mesajı verip programı başarısız olarak sonlandırmanız gerekiyorsa log.Fatal()
  fonksiyonunu veya benzerlerini kullanın:
  ```go
  if err != nil {
      log.Fatal(err)
  }
  ```