import json
PAGES = 'https://nooniinipa.github.io/triampep-form/'
YT = 'vcZ4exPHDug'

def T(s, **o):
    r = {'type': 'text', 'text': s, 'wrap': True}; r.update(o); return r
def B(layout, contents, **o):
    r = {'type': 'box', 'layout': layout, 'contents': contents}; r.update(o); return r

def row(icon, text, soft, num=None, col=None, det=None):
    lead = (B('vertical', [T(str(num), size='lg', weight='bold', color='#FFFFFF', align='center')],
              width='36px', height='36px', cornerRadius='18px', backgroundColor=col, justifyContent='center', flex=0)
            if num else T(icon, size='xxl', flex=0, gravity='top'))
    right = [T(text, size='lg', weight='bold', color='#17324D')]
    if det: right.append(T(det, size='md', color='#4A6078', margin='xs'))
    return B('horizontal', [lead, B('vertical', right, flex=1)],
             spacing='lg', paddingAll='12px', cornerRadius='16px', backgroundColor=soft, margin='md')

def note(icon, text, bg, fg):
    return B('horizontal', [T(icon, size='xl', flex=0), T(text, size='md', weight='bold', color=fg, flex=1, gravity='center')],
             spacing='md', paddingAll='12px', cornerRadius='16px', backgroundColor=bg, margin='lg')

def bubble(n, icon, title, sub, color, soft, body, buttons=None, hero=None):
    head = B('vertical', [
        B('horizontal', [B('vertical', [T('ขั้นที่ %d' % n if n else 'วิดีโอ', size='sm', weight='bold', color=color, align='center')],
                           backgroundColor='#FFFFFF', cornerRadius='20px', paddingAll='4px', width='86px', flex=0)]),
        T(icon + ' ' + title, size='xl', weight='bold', color='#FFFFFF', margin='md'),
        T(sub, size='md', color='#FFFFFF')], backgroundColor=color, paddingAll='18px')
    foot = (buttons or []) + [T('ปัดไปทางซ้าย ดูต่อ ›' if n and n < 11 else ' ', size='sm', color='#8A99AD', align='center', margin='sm')]
    b = {'type': 'bubble', 'size': 'mega', 'header': head,
         'body': B('vertical', body, paddingAll='14px', paddingTop='6px'),
         'footer': B('vertical', foot, spacing='sm', paddingAll='12px', paddingTop='4px')}
    if hero: b['hero'] = hero
    return b

def btn(label, color, uri=None, text=None):
    a = {'type': 'uri', 'label': label, 'uri': uri} if uri else {'type': 'message', 'label': label, 'text': text}
    return {'type': 'button', 'style': 'primary', 'color': color, 'height': 'md', 'action': a}

BL, BLs = '#1E6FD9', '#EAF3FF'
OR, ORs = '#E08A00', '#FFF4DE'
TE, TEs = '#0E9AA0', '#E2F6F6'
RD, RDs = '#D12B4B', '#FFEAEE'
PU, PUs = '#7A4FE0', '#F1EAFF'
SW, SWs = '#E2602C', '#FFEDE4'
GR, GRs = '#16975A', '#E6F6EC'
NV, NVs = '#3B5BDB', '#EAEEFF'

stool = B('horizontal', [B('vertical', [
            {'type': 'image', 'url': PAGES + 'guide/' + f, 'size': 'full', 'aspectRatio': '1:1', 'aspectMode': 'cover'},
            T(l, size='sm', weight='bold', color=c, align='center', margin='sm')], flex=1)
          for f, l, c in [('stool1.jpg', 'ยังไม่พร้อม', '#C8102E'), ('stool2.jpg', 'ยังไม่พร้อม', '#E2602C'),
                          ('stool3.jpg', 'ใกล้พร้อม', '#B08900'), ('stool4.jpg', '⭐ พร้อม', '#16975A')]],
          spacing='sm', margin='md')

cards = [
  bubble(1, '📋', 'วันที่มารับนัด', 'สิ่งที่ต้องทำและต้องแจ้ง', BL, BLs, [
      row('📅', 'จดวันและเวลานัด', BLs, det='เก็บใบนัดและใบคู่มือไว้ด้วยกัน'),
      row('🩺', 'แจ้งโรคประจำตัว และแพ้ยา', BLs, det='เบาหวาน ความดัน หัวใจ ไต เคยแพ้ยาอะไร'),
      row('💊', 'นำยาที่กินทั้งหมดให้พยาบาลดู', BLs, det='รวมยาสมุนไพร วิตามิน ยาฉีด'),
      row('👨‍👩‍👧', 'ให้ญาติ 1–2 คน มาด้วยวันส่องกล้อง', BLs, det='ช่วยดูแลและพากลับบ้าน')]),
  bubble(2, '⚠️', 'ยาที่ต้องระวัง', 'ทำตามที่พยาบาลติ๊กในใบคู่มือ', RD, RDs, [
      row('🩸', 'ยาละลายลิ่มเลือด / ยาบำรุงเลือด', RDs, det='งดก่อนวันนัด 7 วัน ถ้าพยาบาลติ๊กให้งด'),
      row('💉', 'ยาเบาหวาน / ยาฉีดเบาหวาน', RDs, det='งดเช้าวันส่องกล้อง'),
      row('❤️', 'ยาลดความดัน', RDs, det='กินตามที่วิสัญญีแพทย์พิจารณา'),
      note('✋', 'ห้ามหยุดหรือปรับยาเอง สงสัยถามพยาบาล', '#FFF3D6', '#7A4A00')]),
  bubble(3, '🍚', 'เตรียมตัว วันที่ 1–2', 'ก่อนนัด 3 และ 2 วัน · อาหารอ่อน ย่อยง่าย', OR, ORs, [
      row('🐟', 'กินได้: โจ๊กปลา โจ๊กไข่ ข้าวต้มปลา', ORs, det='ต้ม นิ่ม ย่อยง่าย กินได้ทุกมื้อ'),
      row('💧', 'ดื่มน้ำเปล่าได้ตามปกติ', ORs),
      row('🥬', 'งด!!! ผักและผลไม้ทุกชนิด', ORs, det='รวมถึงเห็ด ข้าวโพด ถั่ว งา ข้าวกล้อง'),
      row('🍶', 'ถ้าพยาบาลติ๊กยา MOM', ORs, det='กินก่อนนอน ตามวันที่ในใบคู่มือ')]),
  bubble(4, '💧', 'เตรียมตัว วันที่ 3', 'ก่อนนัด 1 วัน · ดื่มน้ำใสได้ทั้งวัน', TE, TEs, [
      row('💧', 'น้ำเปล่า น้ำซุปใส', TEs, det='ดื่มได้ทั้งวัน'),
      row('🧃', 'น้ำเกลือแร่สีอ่อน เช่น สปอนเซอร์', TEs, det='ห้ามสีแดง สีม่วง'),
      row('🍏', 'น้ำผลไม้ใส น้ำหวานสีใส', TEs, det='ไม่มีเนื้อ ไม่มีกาก'),
      row('🥤', 'กินยาระบายตามเวลาที่ติ๊ก', TEs, det='ระบบจะส่งวิธีกินมาก่อนถึงเวลา')]),
  bubble(5, '🚫', 'วันที่ 3 ห้ามกิน', 'ดื่มได้แค่น้ำใสเท่านั้น', RD, RDs, [
      row('🍚', 'อาหารที่เป็นชิ้น ข้าว โจ๊ก', RDs, det='ทำให้ลำไส้ไม่สะอาด'),
      row('🥛', 'นม น้ำเต้าหู้ โอวัลติน ไมโล', RDs, det='ทำให้มองลำไส้ไม่ชัด'),
      row('☕', 'กาแฟ ชา โอเลี้ยง ทุกชนิด', RDs),
      row('🍇', 'เครื่องดื่มสีแดง สีม่วง', RDs, det='อาจรบกวนการตรวจของคุณหมอ'),
      note('🌙', 'หลังเที่ยงคืน งดน้ำและอาหารทุกชนิด', '#EAEEFF', '#1F2F7A')]),
  bubble(6, '🍶', 'ยา MOM', 'วิธีกิน (ถ้าพยาบาลติ๊กให้)', PU, PUs, [
      row('', 'เขย่าขวดยาก่อนริน', PUs, 1, PU, det='ให้ยาผสมเข้ากันดี'),
      row('', 'ตวงยา 30 ซีซี (2 ช้อนโต๊ะ)', PUs, 2, PU, det='ใช้ถ้วยตวงหรือช้อนโต๊ะ'),
      row('', 'ดื่มยาก่อนนอน', PUs, 3, PU, det='ตามวันที่ในใบคู่มือ แล้วดื่มน้ำตามได้'),
      note('🚻', 'กลางคืนอาจปวดถ่าย เปิดไฟทางเดิน ลุกช้า ๆ', '#FFF3D6', '#7A4A00')]),
  bubble(7, '🧴', 'ยา Swiff', 'วิธีกิน (ถ้าพยาบาลติ๊กให้)', SW, SWs, [
      row('', 'ตวงยา 45 ซีซี (3 ช้อนโต๊ะ)', SWs, 1, SW, det='ตวงให้พอดี ไม่เพิ่ม ไม่ลด'),
      row('', 'ดื่มยาให้หมดตามเวลาที่ติ๊ก', SWs, 2, SW, det='06.00 น. และ/หรือ 18.00 น.'),
      row('', 'ดื่มน้ำตาม 1–2 ลิตร', SWs, 3, SW, det='ค่อย ๆ ดื่ม ช่วยป้องกันการขาดน้ำ'),
      note('🚻', 'อยู่ใกล้ห้องน้ำ ลุกเดินช้า ๆ ระวังหน้ามืด', '#FFF3D6', '#7A4A00')]),
  bubble(8, '🥤', 'ยา PEG วิธีผสม', 'ผงยา 1 ซอง + น้ำ 2 ลิตร', TE, TEs, [
      row('', 'เทผงยา 1 ซอง ลงในน้ำ 2 ลิตร', TEs, 1, TE, det='ใช้น้ำดื่มสะอาด'),
      row('', 'คนให้ผงยาละลายหมด', TEs, 2, TE, det='ไม่เหลือผงก้นภาชนะ'),
      row('', 'เริ่มดื่มตามเวลาที่ติ๊ก', TEs, 3, TE, det='14.00 น. หมดภายใน 16.00 น. หรือ 16.00 น. หมดภายใน 18.00 น.'),
      row('', 'ดื่มแก้วละ 250 ซีซี ทุก 15 นาที', TEs, 4, TE, det='ดื่มให้หมดภายใน 2 ชั่วโมง')]),
  bubble(9, '✅', 'ลำไส้สะอาดหรือยัง', 'ดูสีที่ถ่ายออกมา', GR, GRs, [
      stool, note('🎯', 'เป้าหมาย: น้ำใส หรือเหลืองใส ไม่มีกาก', GRs, '#14713F'),
      note('🚽', '18.00 น. วันที่ 3 ระบบจะส่งการ์ดให้เลือกสี', '#EAF3FF', '#0B3E78'),
      note('📞', 'กินยาครบแล้ว ยังขุ่นมีกาก ให้ถามพยาบาล ห้ามซื้อยาเพิ่มเอง', '#FFF3D6', '#7A4A00')]),
  bubble(10, '🚑', 'อาการผิดปกติ', 'หยุดดื่มยาระบาย แล้วติดต่อทันที', RD, RDs, [
      row('😣', 'ปวดท้องมาก ท้องบวมแข็ง', RDs, det='ไปโรงพยาบาลทันที'),
      row('🤮', 'อาเจียนมาก ดื่มยาไม่ได้', RDs, det='หยุดดื่มยา แล้วติดต่อพยาบาล'),
      row('😵', 'หน้ามืด เป็นลม หายใจลำบาก', RDs, det='ให้ญาติโทร 1669 ทันที')],
      [btn('📞 โทร 1669', '#C8102E', uri='tel:1669'), btn('🚦 ดูอาการทั้งหมด', BL, text='🚦 อาการผิดปกติ')]),
  bubble(11, '🏥', 'เช้าวันส่องกล้อง', 'สิ่งที่ต้องทำก่อนออกจากบ้าน', NV, NVs, [
      row('🌙', 'งดน้ำและอาหาร ตั้งแต่หลังเที่ยงคืน', NVs, det='แปรงฟันได้ แต่ห้ามกลืนน้ำ'),
      row('💉', 'เบาหวาน: งดยาและยาฉีดเช้านี้', NVs, det='ยาอื่นกินตามที่แพทย์สั่ง'),
      row('🪪', 'บัตรประชาชน ใบนัด ยาประจำตัว', NVs, det='ใส่เสื้อผ้าหลวมสบาย ไม่ใส่เครื่องประดับ'),
      row('🚗', 'ญาติพามา และพากลับบ้าน', NVs, det='ห้ามขับรถเองหลังได้ยานอนหลับ')]),
  bubble(0, '🎬', 'ดูวิดีโอ', 'การส่องกล้องตรวจลำไส้ใหญ่', '#C8102E', '#FFEAEE', [
      T('วิดีโอจาก รพ.พระราม 9 ช่วยให้เห็นภาพการส่องกล้อง การเตรียมตัวให้ทำตามคำแนะนำของพยาบาลเป็นหลัก', size='md', color='#3E5A75', margin='md')],
      [btn('▶ เปิดดูวิดีโอ', '#C8102E', uri='https://www.youtube.com/watch?v=' + YT)],
      hero={'type': 'image', 'url': 'https://i.ytimg.com/vi/%s/hqdefault.jpg' % YT, 'size': 'full', 'aspectRatio': '16:9', 'aspectMode': 'cover',
            'action': {'type': 'uri', 'uri': 'https://www.youtube.com/watch?v=' + YT}}),
]
guide = {'type': 'flex', 'altText': '📋 คำแนะนำการเตรียมตัวส่องกล้อง (ปัดซ้ายเพื่อดูต่อ)', 'contents': {'type': 'carousel', 'contents': cards}}
j = json.dumps(guide, ensure_ascii=False, separators=(',', ':'))
open('/home/claude/triampep-form/flex/guide.json', 'w').write(j)
print(len(cards), len(j.encode()))
