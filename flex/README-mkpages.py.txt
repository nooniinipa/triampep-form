"""สร้าง prep.html (คำแนะนำก่อนส่องกล้อง) และ symptoms.html (อาการผิดปกติ) ให้หน้าตาเหมือน aftercare.html"""
import html
CSS = open('/home/claude/work/ac_css.txt').read()
JS = open('/home/claude/work/ac_js.txt').read()
EXTRA = """<style>
.steps{display:flex;flex-direction:column;gap:8px}
.steps div{display:grid;grid-template-columns:40px 1fr;gap:2px 10px;align-items:center;background:var(--s,#F1EAFF);border-radius:14px;padding:10px 12px}
.steps i{grid-row:span 2;font-style:normal;width:36px;height:36px;border-radius:50%;background:var(--c,#7A4FE0);color:#fff;display:grid;place-items:center;font-family:Kanit;font-weight:700}
.steps b{line-height:1.3}.steps span{font-size:.85em;color:#4A6078;line-height:1.35}
.drug{margin-top:16px;border-radius:18px;padding:14px;background:#fff;border:2px solid var(--s)}
.drug h3{font-family:Kanit;font-weight:700;font-size:1.05em;color:var(--c);margin-bottom:10px}
.stool{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;margin-top:6px}
.stool figure{text-align:center;font-size:.72em;font-weight:700}
.stool img{width:100%;aspect-ratio:1;object-fit:cover;border-radius:12px;display:block;margin-bottom:4px}
.vid{display:block;position:relative;border-radius:18px;overflow:hidden;margin-top:4px}
.vid img{width:100%;display:block}
button.vid{width:100%;padding:0;border:0;cursor:pointer}
#s10 iframe{display:block;width:100%;aspect-ratio:16/9;border:0;border-radius:18px;margin-top:4px;background:#000}
.vid::after{content:"▶";position:absolute;left:50%;top:50%;width:68px;height:68px;margin:-34px 0 0 -34px;border-radius:50%;background:rgba(200,16,46,.92);color:#fff;font-size:28px;display:grid;place-items:center}
.go2{display:flex;align-items:center;justify-content:center;gap:8px;margin-top:12px;height:56px;border-radius:16px;background:var(--bl);color:#fff;font-family:Kanit;font-weight:600;text-decoration:none}
.lvls{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:14px}
.lvls a{display:flex;flex-direction:column;gap:2px;text-decoration:none;border-radius:20px;padding:14px 12px;color:#fff;box-shadow:0 4px 14px rgba(0,0,0,.12)}
.lvls a b{font-family:Kanit;font-weight:700;font-size:1.05em;line-height:1.2}
.lvls a span{font-size:.78em;opacity:.95;line-height:1.3}
.lv{display:flex;flex-direction:column;gap:8px}
.lv div{display:grid;grid-template-columns:48px 1fr;gap:2px 10px;align-items:center;background:var(--s);border:2px solid var(--b);border-radius:16px;padding:10px 12px}
.lv .e{grid-row:span 2;width:48px;height:48px;border-radius:14px;background:#fff;display:grid;place-items:center;font-size:26px}
.lv b{color:var(--t);line-height:1.3}.lv span{font-size:.85em;color:#33475B;line-height:1.35}
h2 small{display:block;margin-top:2px}
ul.l li small{display:block;font-size:.82em;color:var(--mut);line-height:1.35;margin-top:2px}
.hero.rd{background:linear-gradient(135deg,#C8102E,#E2453F 60%,#F0795A)}
.hero.rd::after{content:"🚦"}
.hero.gr{background:linear-gradient(135deg,#0E9AA0,#16975A 70%,#3CC17E)}
.hero.gr::after{content:"📋"}
</style>"""
ASK = 'https://liff.line.me/2013028033-USswbbvv/ask.html'

def page(title, icon, sub, nav, body):
    navh = ''.join('<a href="#%s"%s>%s</a>' % (i, ' class="red"' if red else '', html.escape(t)) for i, t, red in nav)
    return f"""<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>{title} | เตรียมเป๊ะ ส่องปั๊บ</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Kanit:wght@500;600;700&family=Sarabun:wght@400;600;700&display=swap" rel="stylesheet">
{CSS}
{EXTRA}
</head>
<body>
<header class="hd">
  <div class="hr"><div class="lg">{icon}</div><div><b>{title}</b><small>{sub}</small></div><div class="sp"></div><button class="ib" id="zoom" aria-label="ขยายตัวอักษร">ก+</button></div>
  <div class="pg"><i id="pg"></i></div>
  <nav class="nav" id="nav">{navh}</nav>
</header>
<main class="wrap">
{body}
  <button class="top" id="top">⬆️ กลับไปด้านบน</button>
</main>
<div class="ft"><div class="in"><a class="ask" href="{ASK}">💬 ถามพยาบาล</a><a class="call" href="tel:1669">🚑 1669</a></div></div>
{JS}
</body>
</html>
"""

def ul(items):
    out = []
    for it in items:
        i, t = it[0], it[1]; no = len(it) > 2 and it[2]
        out.append('<li data-i="%s"%s><span>%s</span></li>' % (i, ' class="no"' if no else '', t.replace('<br>', '')))
    return '<ul class="l">' + ''.join(out) + '</ul>'

def sec(id, n, icon, title, inner, soft='#EAF3FF', style=''):
    return f'<section class="sec" id="{id}"{style}><h2><span class="n" style="--c:{soft}">{icon}</span><span>{n}{title}</span></h2>{inner}</section>'

def steps(c, s, rows):
    return '<div class="steps" style="--c:%s;--s:%s">%s</div>' % (c, s, ''.join(
        '<div><i>%d</i><b>%s</b><span>%s</span></div>' % (k + 1, a, b) for k, (a, b) in enumerate(rows)))

def note(t, style=''):
    return f'<div class="note"{style}>{t}</div>'

def box(h, inner):
    return f'<div class="box"><h3>{h}</h3>{inner}</div>'

# ---------------- prep.html ----------------
prep_nav = [('s0', 'สรุป', 0), ('sv', '▶ วิธีใช้ LINE', 0), ('s1', '📋 วันรับนัด', 0), ('s2', '⚠️ ยาที่ต้องระวัง', 0), ('s3', '🍚 วันที่ 1–2', 0),
            ('s4', '💧 วันที่ 3', 0), ('s5', '🚫 ห้ามกิน', 0), ('s6', '🥤 ยาระบาย', 0), ('s7', '✅ สีอุจจาระ', 0),
            ('s8', '🏥 เช้าวันส่อง', 0), ('s9', '🚨 ผิดปกติ', 1), ('s10', '🎬 วิดีโอ', 0)]
prep = f"""
  <section id="s0" style="scroll-margin-top:130px">
    <div class="hero gr"><small>เตรียมเป๊ะ ส่องปั๊บ</small><h1>เตรียมลำไส้ให้สะอาด<br>ก่อนส่องกล้อง</h1></div>
    <div class="sum">
      <div class="tile"><span class="e">🍚</span><b>ก่อนนัด 3 และ 2 วัน</b><span>อาหารอ่อน ย่อยง่าย งดผักผลไม้</span></div>
      <div class="tile"><span class="e">💧</span><b>ก่อนนัด 1 วัน</b><span>ดื่มน้ำใสได้ทั้งวัน</span></div>
      <div class="tile"><span class="e">🥤</span><b>กินยาระบาย</b><span>ตามวันและเวลาที่พยาบาลติ๊ก</span></div>
      <div class="tile"><span class="e">🌙</span><b>หลังเที่ยงคืน</b><span>งดน้ำและอาหารทุกชนิด</span></div>
      <div class="tile"><span class="e">✅</span><b>ลำไส้สะอาด</b><span>ถ่ายเป็นน้ำใส หรือเหลืองใส</span></div>
      <div class="tile"><span class="e">👨‍👩‍👧</span><b>ญาติมาด้วย</b><span>พามาและพากลับบ้าน</span></div>
    </div>
    <div class="alarm"><div class="t">ปวดท้องมาก • อาเจียนมาก • หน้ามืด</div><div class="s">หยุดดื่มยาระบาย แล้วติดต่อทันที</div><a href="tel:1669">🚑 โทร 1669</a></div>
  </section>
{sec('sv', '', '▶️', 'วิดีโอสอนใช้ LINE <small style="font-family:Sarabun;font-weight:600;font-size:.7em;color:var(--mut)">(1 นาที 40 วินาที · มีเสียงพากย์และตัวหนังสือ)</small>', '<video id="howto" controls playsinline preload="none" poster="video/howto-line.jpg" style="display:block;width:100%;max-width:420px;margin:0 auto;border-radius:18px;background:#000;aspect-ratio:9/16"><source src="video/howto-line.mp4" type="video/mp4"></video>' + note('👵 ผู้สูงอายุ ให้ลูกหลานช่วยดูด้วยกันได้ค่ะ · กดปุ่มขยายมุมขวาล่างเพื่อดูเต็มจอ'), '#E6F6FF')}
{sec('s1', '', '📋', 'วันที่มารับนัด', ul([('📅', 'จดวันและเวลานัด เก็บใบนัดและใบคู่มือไว้ด้วยกัน'), ('🩺', 'แจ้งโรคประจำตัว และประวัติแพ้ยา<br><small>เบาหวาน ความดัน หัวใจ ไต</small>'), ('💊', 'นำยาที่กินทั้งหมดให้พยาบาลดู<br><small>รวมยาสมุนไพร วิตามิน ยาฉีด</small>'), ('👨‍👩‍👧', 'ให้ญาติ 1–2 คน มาด้วยวันส่องกล้อง')]))}
{sec('s2', '', '⚠️', 'ยาที่ต้องระวัง', ul([('🩸', 'ยาละลายลิ่มเลือด / ยาบำรุงเลือด<br><small>งดก่อนวันนัด 7 วัน ถ้าพยาบาลติ๊กให้งด</small>'), ('💉', 'ยาเบาหวาน / ยาฉีดเบาหวาน<br><small>งดเช้าวันส่องกล้อง</small>'), ('❤️', 'ยาลดความดัน<br><small>กินตามที่วิสัญญีแพทย์พิจารณา</small>'), ('✋', 'ห้ามหยุดหรือปรับยาเอง สงสัยให้ถามพยาบาล', 1)]) + note('📄 ทำตามที่พยาบาลติ๊กในใบคู่มือเป็นหลัก'), '#FFE5E9')}
{sec('s3', '', '🍚', 'เตรียมตัว วันที่ 1–2 <small style="font-family:Sarabun;font-weight:600;font-size:.7em;color:var(--mut)">(ก่อนนัด 3 และ 2 วัน)</small>', ul([('🐟', 'กินได้: โจ๊กปลา โจ๊กไข่ ข้าวต้มปลา<br><small>ต้ม นิ่ม ย่อยง่าย กินได้ทุกมื้อ</small>'), ('💧', 'ดื่มน้ำเปล่าได้ตามปกติ'), ('🥬', 'งดผักและผลไม้ทุกชนิด<br><small>รวมถึงเห็ด ข้าวโพด ถั่ว งา ข้าวกล้อง</small>', 1), ('🍶', 'ถ้าพยาบาลติ๊กยา MOM ให้กินก่อนนอน ตามวันที่ในใบคู่มือ')]), '#FFF3D6')}
{sec('s4', '', '💧', 'เตรียมตัว วันที่ 3 <small style="font-family:Sarabun;font-weight:600;font-size:.7em;color:var(--mut)">(ก่อนนัด 1 วัน)</small>', ul([('💧', 'น้ำเปล่า น้ำซุปใส ดื่มได้ทั้งวัน'), ('🧃', 'น้ำเกลือแร่สีอ่อน เช่น สปอนเซอร์<br><small>ห้ามสีแดง สีม่วง</small>'), ('🍏', 'น้ำผลไม้ใส น้ำหวานสีใส<br><small>ไม่มีเนื้อ ไม่มีกาก</small>'), ('🥤', 'กินยาระบายตามเวลาที่ติ๊ก<br><small>ระบบจะส่งวิธีกินมาในแชทก่อนถึงเวลา</small>')]), '#E2F6F6')}
{sec('s5', '', '🚫', 'วันที่ 3 ห้ามกิน', ul([('🍚', 'อาหารที่เป็นชิ้น ข้าว โจ๊ก', 1), ('🥛', 'นม น้ำเต้าหู้ โอวัลติน ไมโล', 1), ('☕', 'กาแฟ ชา โอเลี้ยง ทุกชนิด', 1), ('🍇', 'เครื่องดื่มสีแดง สีม่วง', 1)]) + box('🌙 หลังเที่ยงคืน', '<b>งดน้ำและอาหารทุกชนิด</b> จนกว่าจะส่องกล้องเสร็จ'), '#FFE5E9')}
{sec('s6', '', '🥤', 'วิธีกินยาระบาย <small style="font-family:Sarabun;font-weight:600;font-size:.7em;color:var(--mut)">(เฉพาะยาที่พยาบาลติ๊ก)</small>',
  '<div class="drug" style="--c:#7A4FE0;--s:#F1EAFF"><h3>🍶 ยา MOM</h3>' + steps('#7A4FE0', '#F1EAFF', [('เขย่าขวดยาก่อนริน', 'ให้ยาผสมเข้ากันดี'), ('ตวงยา 30 ซีซี (2 ช้อนโต๊ะ)', 'ใช้ถ้วยตวงหรือช้อนโต๊ะ'), ('ดื่มยาก่อนนอน', 'ตามวันที่ในใบคู่มือ แล้วดื่มน้ำตามได้')]) + '</div>'
  + '<div class="drug" style="--c:#E2602C;--s:#FFEDE4"><h3>🧴 ยา Swiff</h3>' + steps('#E2602C', '#FFEDE4', [('ตวงยา 45 ซีซี (3 ช้อนโต๊ะ)', 'ตวงให้พอดี ไม่เพิ่ม ไม่ลด'), ('ดื่มยาให้หมดตามเวลาที่ติ๊ก', '06.00 น. และ/หรือ 18.00 น.'), ('ดื่มน้ำตาม 1–2 ลิตร', 'ค่อย ๆ ดื่ม ป้องกันการขาดน้ำ')]) + '</div>'
  + '<div class="drug" style="--c:#0E9AA0;--s:#E2F6F6"><h3>🥤 ยา PEG (ผง 1 ซอง + น้ำ 2 ลิตร)</h3>' + steps('#0E9AA0', '#E2F6F6', [('เทผงยา 1 ซอง ลงในน้ำ 2 ลิตร', 'ใช้น้ำดื่มสะอาด'), ('คนให้ผงยาละลายหมด', 'ไม่เหลือผงก้นภาชนะ'), ('เริ่มดื่มตามเวลาที่ติ๊ก', '14.00 น. หมดภายใน 16.00 น. หรือ 16.00 น. หมดภายใน 18.00 น.'), ('ดื่มแก้วละ 250 ซีซี ทุก 15 นาที', 'ให้หมดภายใน 2 ชั่วโมง')]) + '</div>'
  + note('🚻 อยู่ใกล้ห้องน้ำ เปิดไฟทางเดิน ลุกเดินช้า ๆ ระวังหน้ามืด', ' style="background:#FFF6E0;color:#7A4A00"'), '#F1EAFF')}
{sec('s7', '', '✅', 'ลำไส้สะอาดหรือยัง', '<p style="font-size:.9em;color:var(--mut)">ดูสีที่ถ่ายออกมา เทียบกับภาพ</p><div class="stool">'
  + ''.join(f'<figure><img src="guide/{f}" alt="{l}" loading="lazy"><span style="color:{c}">{l}</span></figure>' for f, l, c in [('stool1.jpg', 'ยังไม่พร้อม', '#C8102E'), ('stool2.jpg', 'ยังไม่พร้อม', '#E2602C'), ('stool3.jpg', 'ใกล้พร้อม', '#B08900'), ('stool4.jpg', '⭐ พร้อม', '#16975A')])
  + '</div>' + note('🎯 เป้าหมาย: น้ำใส หรือเหลืองใส ไม่มีกาก', ' style="background:#E9F8EF;color:#0B6B3C;font-weight:700"')
  + note('🚽 18.00 น. วันที่ 3 ระบบจะส่งการ์ดให้เลือกสีในแชท') + note('📞 กินยาครบแล้วยังขุ่นมีกาก ให้ถามพยาบาล ห้ามซื้อยาเพิ่มเอง', ' style="background:#FFF6E0;color:#7A4A00"'), '#E9F8EF')}
{sec('s8', '', '🏥', 'เช้าวันส่องกล้อง', ul([('🌙', 'งดน้ำและอาหาร ตั้งแต่หลังเที่ยงคืน<br><small>แปรงฟันได้ แต่ห้ามกลืนน้ำ</small>'), ('💉', 'เบาหวาน: งดยาและยาฉีดเช้านี้<br><small>ยาอื่นกินตามที่แพทย์สั่ง</small>'), ('🪪', 'บัตรประชาชน ใบนัด ยาประจำตัว<br><small>ใส่เสื้อผ้าหลวมสบาย ไม่ใส่เครื่องประดับ</small>'), ('🚗', 'ญาติพามาและพากลับบ้าน<br><small>ห้ามขับรถเองหลังได้ยานอนหลับ</small>')]), '#EAEEFF')}
{sec('s9', '', '🚨', '<span style="color:#9E0B24">อาการผิดปกติ ระหว่างเตรียมลำไส้</span>', '<div class="red">'
  + '<div><span class="e">😣</span><b>ปวดท้องมาก ท้องบวมแข็ง</b><span>ไปโรงพยาบาลทันที</span></div>'
  + '<div><span class="e">🤮</span><b>อาเจียนมาก ดื่มยาไม่ได้</b><span>หยุดดื่มยา แล้วติดต่อพยาบาล</span></div>'
  + '<div><span class="e">😵</span><b>หน้ามืด เป็นลม หายใจลำบาก</b><span>ให้ญาติโทร 1669 ทันที</span></div></div>'
  + '<a class="go2" href="symptoms.html">🚦 ดูอาการทั้งหมด</a>', '#FFE5E9', ' style="border:3px solid #FFC9D1"')}
{sec('s10', '', '🎬', 'วิดีโอการส่องกล้องตรวจลำไส้ใหญ่', '<button class="vid" id="vid" type="button" aria-label="เล่นวิดีโอ"><img src="https://i.ytimg.com/vi/vcZ4exPHDug/hqdefault.jpg" alt="วิดีโอ" loading="lazy"></button>'
  + '<script>document.getElementById("vid").addEventListener("click",function(){var f=document.createElement("iframe");f.src="https://www.youtube-nocookie.com/embed/vcZ4exPHDug?autoplay=1&rel=0&playsinline=1&modestbranding=1";f.allow="autoplay; encrypted-media; fullscreen; picture-in-picture";f.allowFullscreen=true;f.title="วิดีโอการส่องกล้อง";this.replaceWith(f);});</script>'
  + '<p style="font-size:.85em;color:var(--mut);margin-top:8px">วิดีโอจาก รพ.พระราม 9 ช่วยให้เห็นภาพการส่องกล้อง การเตรียมตัวให้ทำตามคำแนะนำของพยาบาลเป็นหลัก · แตะภาพเพื่อเล่นในหน้านี้</p>', '#FFE5E9')}
"""
open('/home/claude/triampep-form/prep.html', 'w').write(page('คำแนะนำก่อนส่องกล้อง', '📋', 'เตรียมลำไส้ · เตรียมเป๊ะ ส่องปั๊บ', prep_nav, prep))

# ---------------- symptoms.html ----------------
LV = {
 'sos': ('🚑 โทร 1669 ทันที', 'ไม่ต้องรอพยาบาลตอบ', '#9E0B24', '#FFF0F2', '#FFC9D1', '#9E0B24', [
   ('😵', 'หน้ามืดมาก เป็นลม หมดสติ', 'โทร 1669 ทันที · ให้นอนราบ ญาติอยู่ใกล้ ๆ'),
   ('🫁', 'เจ็บหน้าอก หายใจลำบาก', 'โทร 1669 ทันที · หยุดดื่มยาระบาย'),
   ('😶', 'ปากบวม หน้าบวม หายใจติดขัด', 'อาจแพ้ยา · หยุดดื่มยาระบาย · โทร 1669 ทันที'),
   ('😪', 'ซึมลง สับสน หรือชัก', 'โทร 1669 ทันที · ญาติอยู่ใกล้ ๆ ตลอด')]),
 'red': ('🔴 อาการหนัก', 'หยุดยาระบาย ไปโรงพยาบาลทันที', '#D12B4B', '#FFF0F2', '#FFC9D1', '#9E0B24', [
   ('😣', 'ปวดท้องรุนแรง', 'หยุดดื่มยาระบาย · ไปโรงพยาบาลทันที'),
   ('🎈', 'ท้องบวมแข็ง ไม่ถ่าย ไม่ผายลม', 'หยุดดื่มยาระบาย · ไปโรงพยาบาลทันที'),
   ('🤮', 'อาเจียนไม่หยุด ดื่มน้ำไม่ได้', 'หยุดดื่มยาระบาย · ไปโรงพยาบาลทันที'),
   ('🩸', 'ถ่ายเป็นเลือดจำนวนมาก', 'ไปโรงพยาบาลทันที')]),
 'yel': ('🟡 ควรแจ้งพยาบาล', 'ติดต่อพยาบาลเพื่อรับคำแนะนำ', '#E08A00', '#FFF6E0', '#FFD98A', '#7A4A00', [
   ('🤢', 'คลื่นไส้ อาเจียน จนดื่มยาไม่ได้', 'พักดื่มยาก่อน · ติดต่อพยาบาล'),
   ('⏰', 'กินยาระบายแล้ว ไม่ถ่ายตามเวลา', 'ติดต่อพยาบาล · ห้ามเพิ่มยาระบายเอง'),
   ('💩', 'กินยาครบแล้ว ยังถ่ายมีกาก', 'ติดต่อพยาบาล เพื่อรับคำแนะนำเพิ่ม'),
   ('💫', 'เวียนศีรษะ หน้ามืดเล็กน้อย', 'นั่งหรือนอนพัก · ให้ญาติอยู่ใกล้ ๆ · ถ้าไม่ดีขึ้น ติดต่อโรงพยาบาล'),
   ('💧', 'ปากแห้ง กระหายน้ำ ปัสสาวะน้อย', 'อาจขาดน้ำ · ติดต่อพยาบาล'),
   ('🫨', 'มือสั่น เหงื่อออก ใจสั่น (ผู้ป่วยเบาหวาน)', 'ตรวจน้ำตาลถ้าทำได้ · ทำตามแผนแก้น้ำตาลต่ำ · ติดต่อทีมรักษา')]),
 'grn': ('🟢 พบบ่อย ไม่อันตราย', 'ดูแลตัวเองได้ ถ้าแย่ลงให้ติดต่อ', '#16975A', '#F2FAF5', '#BFE8D0', '#0B6B3C', [
   ('🚽', 'ถ่ายบ่อย ถ่ายเป็นน้ำ', 'อยู่ใกล้ห้องน้ำ · ดื่มน้ำใสตามแผนที่กำหนด'),
   ('😖', 'ปวดบิดท้องเล็กน้อย', 'นั่งพัก ผ่อนคลาย'),
   ('🫃', 'ท้องอืดเล็กน้อย', 'ค่อย ๆ เดิน หรือขยับร่างกาย'),
   ('🥴', 'คลื่นไส้เล็กน้อย', 'พักดื่มยาสักครู่ · ดีขึ้นแล้วค่อย ๆ ดื่มต่อ'),
   ('🔥', 'แสบร้อนบริเวณก้น', 'ล้างด้วยน้ำสะอาด · ซับเบา ๆ ไม่ถูแรง'),
   ('🥱', 'หิว หรืออ่อนเพลียเล็กน้อย', 'ดื่มน้ำหวานใสตามแผน ถ้าไม่มีข้อห้าม และยังไม่ถึงเวลางดน้ำ')])}
sym_nav = [('s0', 'สรุป', 0), ('sos', '🚑 1669', 1), ('red', '🔴 อาการหนัก', 1), ('yel', '🟡 แจ้งพยาบาล', 0), ('grn', '🟢 พบบ่อย', 0)]
tiles = ''.join(f'<a href="#{k}" style="background:{v[2]}"><b>{v[0]}</b><span>{v[1]}</span></a>' for k, v in LV.items())
secs = ''
for k, (t, s, c, soft, bd, tx, rows) in LV.items():
    items = ''.join(f'<div><span class="e">{e}</span><b>{a}</b><span>👉 {b}</span></div>' for e, a, b in rows)
    extra = ('<a class="go2" href="tel:1669" style="background:#C8102E">🚑 โทร 1669 ทันที</a>' if k in ('sos', 'red')
             else f'<a class="go2" href="{ASK}" style="background:#06C755">💬 ถามพยาบาล</a>')
    secs += (f'<section class="sec" id="{k}" style="border:3px solid {bd}"><h2><span class="n" style="--c:{soft}">{t.split()[0]}</span>'
             f'<span style="color:{tx}">{t.split(" ", 1)[1]}<br><small style="font-family:Sarabun;font-weight:600;font-size:.72em;color:var(--mut)">{s}</small></span></h2>'
             f'<div class="lv" style="--s:{soft};--b:{bd};--t:{tx}">{items}</div>{extra}</section>\n')
sym = f"""
  <section id="s0" style="scroll-margin-top:130px">
    <div class="hero rd"><small>เตรียมเป๊ะ ส่องปั๊บ</small><h1>อาการผิดปกติ<br>ระหว่างเตรียมลำไส้</h1></div>
    <p style="margin:12px 4px 0;font-weight:700">แตะระดับอาการเพื่อดูวิธีปฏิบัติ</p>
    <div class="lvls">{tiles}</div>
    <div class="note" style="margin-top:14px">💡 ไม่แน่ใจว่าอยู่ระดับไหน ให้ทำตามระดับที่ <b>หนักกว่า</b> ไว้ก่อน</div>
  </section>
{secs}"""
open('/home/claude/triampep-form/symptoms.html', 'w').write(page('อาการผิดปกติ', '🚦', 'ระหว่างเตรียมลำไส้ · เตรียมเป๊ะ ส่องปั๊บ', sym_nav, sym))
print('ok')
