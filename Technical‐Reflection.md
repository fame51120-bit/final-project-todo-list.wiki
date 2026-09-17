# Technical Reflection - DevOps Engineer

สิ่งที่ได้เรียนรู้จากวิชา DevOps:

1. Security ต้องทำตั้งแต่เริ่ม (Shift-Left)
การสร้าง Dockerfile ที่รันด้วย non-root user appuser ทำให้ระบบปลอดภัยขึ้นมาก

2. Performance คือ Feature สำคัญ
การใช้ Multi-stage build ลดขนาด image จาก 187MB เหลือ 68MB (ลด 63.6%) ทำให้ deploy เร็วขึ้นและประหยัดทรัพยากร

3. Documentation คือ Product
README ที่ครบถ้วนทั้ง Prerequisites, Installation, Architecture, Usage ทำให้คนอื่นรันโปรเจคต่อได้ทันทีใน 3 คำสั่ง

สรุป: DevOps คือวัฒนธรรมที่เชื่อม Dev และ Ops ด้วย Automation, Security และ Documentation