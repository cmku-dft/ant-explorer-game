# มดน้อยนักสำรวจ · Little Ant Explorer

เกมมดสำหรับ iPad และคอมพิวเตอร์ เล่นในเบราว์เซอร์ได้เลย ไม่ต้องติดตั้ง
An ant colony game for iPad and desktop. Runs in the browser, nothing to install.

**เล่น / Play:** https://cmku-dft.github.io/ant-explorer-game/

## วิธีเล่น / How to play

- ลากนิ้วบนจอเพื่อเดิน (หรือ WASD / ลูกศร) · Drag on the screen to walk (or WASD / arrow keys)
- ออกไปหาอาหาร แล้วแบกลงรูกลับเข้ารัง · Find food and carry it down the hole into the nest
- ห้องตัวอ่อน 🥚 ป้อนตัวอ่อนให้โตเป็นมดงาน · Nursery: feed larvae so they become workers
- ห้องคลัง 📦 เก็บอาหารไว้กินตอนกลางคืน · Pantry: store food for the night
- ในรัง ดันดินค้างไว้เพื่อขุดขยายห้อง · Inside, push against soil to dig bigger rooms
- รอยกลิ่นสีม่วงพามดงานไปขนอาหารต่อ · Your purple scent trail leads workers to the food
- ระวังแมงมุม ซ่อนตัวในกองใบไม้ได้ · Watch out for spiders; hide in leaf piles
- กบริมน้ำตวัดลิ้นจับมด และกิ้งก่าวิ่งไล่ตอนกลางวัน ตัวใหญ่เกินสู้ตัวเดียว ต้องให้มดทหารช่วยกันไล่ · Frogs by the ponds flick their tongues at ants and lizards hunt by day; too big to fight alone, so bring soldiers to drive them off
- ยืนข้างกองอาหารแล้วกด 📣 เรียกมดงานมาช่วยขน · อาหารชิ้นใหญ่ (ลูกอมยักษ์ ลูกโอ๊ก ซากแมลงหลายชนิด) ต้องใช้มด 3–5 ตัวช่วยกันลากกลับรัง · Stand by a food pile and press 📣 to call workers to carry it; big food (giant candy, acorns, several kinds of dead insects) takes 3–5 ants to haul home
- รังมดฟ้าเป็นกลาง ผูกมิตรได้ด้วยการเอาอาหารไปให้ (ช่วยปกป้องรังและแบ่งอาหารหน้าหนาว) หรือทำศึกก็ได้ มดฟ้าพ่นกรดจากระยะไกล · A neutral blue ant nest: befriend it with gifts of food (it helps defend you and shares food in winter) or go to war; blue ants spray acid from a distance
- ไล่ราชินีของรังอื่นได้แล้ว ส่งราชินีรุ่นลูกของเราไปยึดรังร้างเป็นรังลูกได้ (ต้องพาเดินไปส่ง) รังลูกหาอาหารส่งกลับมาและเป็นจุดพัก · After driving out another nest's queen, lead one of your own daughter queens there to found a daughter nest, which forages for you and serves as a rest stop
- มีสี่ฤดู ฤดูละ 9 วันในเกม (1 วันในเกม = 10 วัน) ตุนอาหารให้พอก่อนฤดูหนาว · Four seasons of 9 game days each (one game day = 10 days); stock the pantry before winter
- มดเหลืองจากอีกรังออกมาแย่งอาหาร และยกพลมาปล้นคลังทุก 3 วัน (เริ่มวันที่ 4) · ลงไปในรังของมันได้ ขนเสบียง ขโมยดักแด้มาเลี้ยง และไล่ราชินีเพื่อให้รังแตก · Yellow ants from a rival nest compete for food and raid your pantry every third day (from day 4); go down into their nest to take supplies, carry off pupae to raise, and drive out the queen to make the nest fall
- ขอบสวนทิศตะวันตกมีประตูหลังบ้านคน เข้าไปในครัวได้: ของกินเยอะ แต่มีหุ่นยนต์ดูดฝุ่น เท้ายักษ์ (มีเงาเตือน) แมงมุมกระโดด จิ้งจก · พรมซ่อนตัวได้ · พามดงานที่สั่ง "ตาม" เข้าไป แล้วกด 📣 ข้างกองอาหาร มันจะเดินแถวขนกลับรัง หรือคาบมากด "วาง" ที่ประตู · The west edge of the garden has a back door into a house kitchen: lots of food, but a robot vacuum, a giant foot (watch for its shadow), jumping spiders and a gecko. Rugs hide you. Bring following workers and press 📣 by a food pile so they carry it home, or carry food to the door and press Drop

ปุ่มภาษา เสียง และดนตรีอยู่ที่หน้าแรกและในเมนูรัง
Language, sound and music switches are on the title screen and in the nest menu.

## เซฟ / Saving

เกมบันทึกอัตโนมัติในเบราว์เซอร์ของเครื่องที่เล่น (localStorage) บน iPad แนะนำให้กด Share → Add to Home Screen เพื่อให้เซฟอยู่ถาวร
The game saves automatically in the browser of the device you play on. On iPad, use Share → Add to Home Screen so the save is kept.

## เทคนิค / Tech

ไฟล์เดียว `index.html` ใช้ HTML5 Canvas 2D และ Web Audio ไม่มีไลบรารีหรือขั้นตอน build กราฟิก เสียง และดนตรีสร้างด้วยโค้ดทั้งหมด
One file, `index.html`: HTML5 Canvas 2D and Web Audio, no libraries and no build step. Graphics, sound and music are all generated in code.
- v37: รังลูกเดินลงไปข้างในได้ (ราชินีรุ่นลูก ห้องคลังฝาก/หยิบเสบียง เติมหัวใจ) และการบุกรังลูกเป็นการสู้จริงบนพื้นดิน มดทหารที่ส่งไปประจำยืนเฝ้าและสู้ให้เห็น
- v38: รังใต้ดินใหญ่ขึ้น (60×44 ช่อง เซฟเดิมย้ายเข้าให้เอง) หินเจาะได้แต่ช้า จำนวนมดสูงสุดขึ้นกับขนาดรัง (40–100 ตัว) ดักแด้รอเมื่อรังเต็ม และมีระบบเตือนเมื่อเครื่องหน่วง
- v39: ด้วง 4 ชนิด: ด้วงเขียวเงา (แกล้งตาย แมงมุมจับกิน) ด้วงกว่าง (ต้องรุม 5 ตัว) ด้วงมูลสัตว์ (ทิ้งก้อนให้ขน) ด้วงดิน (นักล่ากลางคืน) สมุดบันทึกสัตว์เป็น 16 ชนิด
- v40: แผนที่ที่สอง "ป่า" เข้าทางป้ายที่ขอบสวนทิศตะวันออก มีต้นไม้ใหญ่ ลำธาร รังผึ้ง และแมลงใหม่ 5 ชนิด (หนอนผีเสื้อที่กลายเป็นผีเสื้อ ตั๊กแตน ผึ้ง จักจั่น แมลงปอ) สมุดบันทึกสัตว์เป็น 21 ชนิด
- v41: หญ้าสูงไว้หลบ (ทั้งสวนและป่า) รังลูกในป่า เรียกมดที่นั่นมาช่วยขน รวงผึ้งและผลไม้ร่วงเป็นอาหารใหม่ มดทหารตามเข้าป่าได้
- v42: ปุ่ม 🐜 สั่งมดงานให้เดินตามเรา (สูงสุด 6 ตัว) พาลงรังมดเหลือง มดฟ้า หรือรังลูก มันจะช่วยขนเสบียงออกมาแล้วเดินกลับรังเอง
- v43: เลือกจำนวนมดทหารและมดงานที่เดินตามได้ด้วยปุ่ม − / + ข้างปุ่มสั่ง
- v44: แผนที่ที่สาม "ครัวบ้านคน" เข้าทางประตูหลังบ้านที่ขอบสวนทิศตะวันตก มีห้องโถง ครัว ห้องนั่งเล่น แสงแดดจากหน้าต่าง แมวนอนหลับ หุ่นยนต์ดูดฝุ่น เท้าคน แมงมุมกระโดด จิ้งจก แมลงสาบ แมลงวัน อาหารใหม่ 4 ชนิด (ข้าว คุกกี้ แยม อาหารแมว) มดงานที่ตามเราช่วยขนกลับรัง ในบ้านไม่หนาว สมุดบันทึกสัตว์เป็น 27 ชนิด เซฟเดิมใช้ต่อได้
- v45: ประตูในบ้านชัดขึ้น: ป้าย "วางอาหารตรงนี้" กับ "ออกไปสวน" มดรับของยืนรอ (ไม่เดินวน) แล้วคาบของวิ่งออกประตูเมื่อเรากดวาง
- v46: แก้บั๊กมดทหารที่ตามลงรังมดเหลือง/มดฟ้าติดอยู่ที่ปากรู (ตอนนี้เดินตามลงไปเป็นแถว) · แมวในบ้านวาดใหม่ ตัวใหญ่ขึ้น นอนขดตอนกลางวัน ตื่นมาหมอบมองเราและเอาอุ้งเท้าตบได้ (ไม่เสียหัวใจ) สมุดบันทึกสัตว์เป็น 28 ชนิด
- v47: วาดแมวใหม่ทั้งสองท่า: ท่านอนขดเป็นตัวแมวก้อนเดียว (หลังโค้ง หัวซุก ต้นขา เท้า หางเรียวมีปล้อง) ลายเสือเป็นขีดเรียว มีขน แสงเงา หน้าแมวมีแก้มและสันจมูกขาว
- v48: มดทหารที่สั่งให้ตามตอนเราอยู่ไกลรัง ไม่โผล่มาข้างตัวแล้ว: จะวิ่งเข้ามาจากนอกจอตามทางกลับรัง และเดินอ้อมน้ำ/สิ่งกีดขวางตามเราได้
