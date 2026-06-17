# BT3 - Tich hop Spring Security co ban

## Phan 1 - Phan tich logic

Ban truy cap `/products` ma khong can dang nhap vi project goc chua co dependency `spring-boot-starter-security`.

- Khong co Security Filter Chain nao duoc auto-configure.
- Moi request di thang vao controller.
- Vi vay `/products` tra danh sach san pham ngay lap tuc.

Nguyen nhan goc re khong nam o controller, ma nam o viec ung dung chua tich hop bat ky lop bao mat nao.

## Phan 2 - Thuc thi

Da bo sung:

- `spring-boot-starter-security`
- `SecurityFilterChain` cho phep `"/"` cong khai
- moi endpoint khac deu phai dang nhap
- tai khoan test trong `application.properties`
  - `admin / password123`
