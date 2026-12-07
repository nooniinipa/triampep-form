import json
PAGES = 'https://nooniinipa.github.io/triampep-form/'
YT = 'vcZ4exPHDug'

def T(s, **o):
    r = {'type': 'text', 'text': s, 'wrap': True}; r.update(o); return r
def B(layout, contents, **o):
    r = {'type': 'box', 'layout': layout, 'contents': contents}; r.update(o); return r

def row(icon, text, soft, num=None, col=None):
    lead = (B('vertical', [T(str(num), size='lg', weight='bold', color='#FFFFFF', align='center')],
              width='36px', height='36px', cornerRadius='18px', backgroundColor=col, justifyContent='center', flex=0)
            if num else T(icon, size='xxl', flex=0, gravity='center'))
    return B('horizontal', [lead, T(text, size='lg', weight='bold', color='#17324D', flex=1, gravity='center')],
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
  bubble(1, '📋', 'วันที่มารับนัด', 'สิ่งที่ต้องทำ', BL, BLs, [
      row('📅', 'จดวันและเวลานัด', BLs), row('🩺', 'แจ้งโรคประจำตัว และแพ้ยา', BLs),
      row('💊', 'แจ้งยาทุกชนิดที่กินอยู่', BLs), row('👨‍👩‍👧', 'ให้ญาติมาด้วยวันส่องกล้อง', BLs)]),
  bubble(2, '⚠️', 'ยาที่ต้องระวัง', 'แจ้งแพทย์ทุกครั้ง', RD, RDs, [
      row('💉', 'ยาเบาหวาน / อินซูลิน', RDs), row('🩸', 'ยาละลายลิ่มเลือด เช่น แอสไพริน', RDs),
      row('🔴', 'ยาบำรุงเลือด (ธาตุเหล็ก)', RDs),
      note('✋', 'งดยาตามที่พยาบาลติ๊กในใบคู่มือ ห้ามหยุดยาเอง', '#FFF3D6', '#7A4A00')]),
  bubble(3, '🍚', 'เตรียมตัว วันที่ 1–2', 'กินอาหารอ่อน ย่อยง่าย', OR, ORs, [
      row('🐟', 'โจ๊กปลา', ORs), row('🥚', 'โจ๊กไข่', ORs), row('🍲', 'ข้าวต้มปลา', ORs),
      note('🚫', 'งด!!! ผักและผลไม้ทุกชนิด', '#FFE4E8', '#8A0F25')]),
  bubble(4, '💧', 'เตรียมตัว วันที่ 3', 'ดื่มน้ำใสได้ทั้งวัน', TE, TEs, [
      row('💧', 'น้ำเปล่า', TEs), row('🥣', 'น้ำซุปใส', TEs),
      row('🧃', 'เกลือแร่สีอ่อน (ห้ามสีแดง)', TEs), row('🍏', 'น้ำผลไม้ใส ไม่มีกาก', TEs)]),
  bubble(5, '🚫', 'วันที่ 3 ห้ามกิน', 'ดื่มได้แค่น้ำใสเท่านั้น', RD, RDs, [
      row('🍚', 'อาหารที่เป็นชิ้น ข้าว โจ๊ก', RDs), row('🥛', 'นม โอวัลติน ไมโล', RDs),
      row('☕', 'กาแฟ ชา โอเลี้ยง', RDs), row('🍇', 'เครื่องดื่มสีแดง สีม่วง', RDs),
      note('🌙', 'หลังเที่ยงคืน งดน้ำและอาหารทุกชนิด', '#EAEEFF', '#1F2F7A')]),
  bubble(6, '🍶', 'ยา MOM', 'วิธีกิน (ถ้าพยาบาลติ๊กให้)', PU, PUs, [
      row('', 'เขย่าขวดยาก่อนริน', PUs, 1, PU), row('', 'ตวงยา 30 ซีซี (2 ช้อนโต๊ะ)', PUs, 2, PU),
      row('', 'ดื่มยาก่อนนอน ตามวันที่ในใบคู่มือ', PUs, 3, PU)]),
  bubble(7, '🧴', 'ยา Swiff', 'วิธีกิน (ถ้าพยาบาลติ๊กให้)', SW, SWs, [
      row('', 'ตวงยา 45 ซีซี (3 ช้อนโต๊ะ)', SWs, 1, SW), row('', 'ดื่มยาเวลา 06.00 หรือ 18.00 น. ตามที่ติ๊ก', SWs, 2, SW),
      row('', 'ดื่มน้ำตาม 1–2 ลิตร ค่อย ๆ ดื่ม', SWs, 3, SW)]),
  bubble(8, '🥤', 'ยา PEG วิธีผสม', 'ผงยา 1 ซอง + น้ำ 2 ลิตร', TE, TEs, [
      row('', 'เทผงยา 1 ซอง ลงในน้ำ 2 ลิตร', TEs, 1, TE), row('', 'คนให้ผงยาละลายหมด', TEs, 2, TE),
      row('', 'เริ่มดื่ม 14.00 หรือ 16.00 น. ให้หมดใน 2 ชั่วโมง', TEs, 3, TE),
      row('', 'ดื่มแก้วละ 250 ซีซี ทุก 15 นาที', TEs, 4, TE)]),
  bubble(9, '✅', 'ลำไส้สะอาดหรือยัง', 'ดูสีที่ถ่ายออกมา', GR, GRs, [
      stool, note('🎯', 'เป้าหมาย: น้ำใส หรือเหลืองใส ไม่มีกาก', GRs, '#14713F'),
      note('📞', 'กินยาครบแล้ว ยังขุ่นมีกาก ให้ถามพยาบาล', '#FFF3D6', '#7A4A00')]),
  bubble(10, '🚑', 'อาการผิดปกติ', 'หยุดยา แล้วติดต่อทันที', RD, RDs, [
      row('😣', 'ปวดท้องมาก ท้องบวมแข็ง', RDs), row('🤮', 'อาเจียนมาก ดื่มยาไม่ได้', RDs),
      row('😵', 'หน้ามืด เป็นลม หายใจลำบาก', RDs)],
      [btn('📞 โทร 1669', '#C8102E', uri='tel:1669'), btn('🚦 ดูอาการทั้งหมด', BL, text='🚦 อาการผิดปกติ')]),
  bubble(11, '🏥', 'เช้าวันส่องกล้อง', 'สิ่งที่ต้องทำ', NV, NVs, [
      row('🌙', 'งดน้ำและอาหาร ตั้งแต่หลังเที่ยงคืน', NVs), row('💉', 'เบาหวาน: งดยาและยาฉีดเช้านี้', NVs),
      row('🪪', 'นำบัตรประชาชน ใบนัด ยาประจำตัว', NVs), row('🚗', 'ญาติพามา ห้ามขับรถกลับเอง', NVs)]),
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
