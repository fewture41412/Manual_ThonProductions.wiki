# As a student, I want to have the list of items that I can borrow from the department. So that, I can work on my assignment/project.

## คู่มือการใช้งาน
หลังจากการ Login เข้ามาแล้ว ให้กดเข้าไปที่หน้า "DASHBOARD" จะพบหัวข้อ "ADMIN DASHBOARD" ซึ่งจะมีข้อมูลอยู่ 2 ช่อง ดังนี้
* Book Issued (หนังสือที่ถูกยืม)
     => ระบุจำนวนหนังสือที่ User นี้ทำการยืมไป
* Books Not Returned Yet (หนังสือที่ยังไม่ได้คืน)
     => ระบุจำนวนหนังสือที่ User นี้ทำการยืมไปแล้ว แต่ยังไม่ได้นำมาคืน     

*หมายเหตุ หากจำนวนของ Books Not Returned Yet = 0 และจำนวนของ Book Issued >= 1 แสดงว่า User นี้ไม่มีรายการค้าง หรือได้คืนหนังสือไปหมดทุกเล่มแล้ว