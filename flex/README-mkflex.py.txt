import json, re
d=json.load(open('/tmp/guide.json'))
PAGES='https://nooniinipa.github.io/triampep-form/'
ASK='https://liff.line.me/2013028033-USswbbvv/ask.html'
def T(s,**o): r={'type':'text','text':s,'wrap':True}; r.update(o); return r
def box(layout,contents,**o): r={'type':'box','layout':layout,'contents':contents}; r.update(o); return r
def row(e,t,size='md',color='#17324D',bold=False):
    return box('horizontal',[T(e,size='lg',flex=0,gravity='top'),T(t,size=size,color=color,flex=1,weight='bold' if bold else 'regular')],spacing='md',margin='md')
NOTE={'w':('#FFF3D6','#7A4A00'),'i':('#E8F2FF','#0B3E78'),'r':('#FFE4E8','#8A0F25')}
def guide_bubble(i,m,blocks):
    body=[]
    for b in blocks:
        k=b[0]
        if k in ('','ok','no'):
            col={'':'#17324D','ok':'#14713F','no':'#B3123A'}[k]
            if b[1]: body.append(T(b[1],size='md',weight='bold',color=col,margin='lg'))
            for e,t in b[2]: body.append(row(e,t))
        elif k in NOTE:
            bg,fg=NOTE[k]
            body.append(box('horizontal',[T(b[1],size='lg',flex=0),T(b[2],size='md',color=fg,weight='bold',flex=1)],spacing='md',margin='lg',paddingAll='12px',cornerRadius='14px',backgroundColor=bg))
        elif k=='scale':
            cells=[]
            for img,lab,c in [('stool1.jpg','ยังไม่พร้อม','#C8102E'),('stool2.jpg','ยังไม่พร้อม','#E2602C'),('stool3.jpg','ใกล้พร้อม','#B08900'),('stool4.jpg','⭐ พร้อม','#16975A')]:
                cells.append(box('vertical',[{'type':'image','url':PAGES+'guide/'+img,'size':'full','aspectRatio':'1:1','aspectMode':'cover'},T(lab,size='xs',align='center',color=c,weight='bold',margin='sm')],flex=1,cornerRadius='10px'))
            body.append(box('horizontal',cells,spacing='sm',margin='md'))
    foot=[]
    if i==5:
        foot=[{'type':'button','style':'primary','color':'#C8102E','height':'md','action':{'type':'uri','label':'📞 โทร 1669','uri':'tel:1669'}},
              {'type':'button','style':'primary','color':'#1E6FD9','height':'md','action':{'type':'message','label':'🚦 ดูอาการผิดปกติ','text':'🚦 อาการผิดปกติ'}}]
    foot.append(T('ปัดไปทางซ้าย ดูขั้นต่อไป ›' if i<6 else '✅ ครบ 7 ขั้นตอนแล้ว สงสัยกด "ถามพยาบาล" ในเมนูได้เลย',size='sm',color='#5B7590',align='center',margin='sm'))
    return {'type':'bubble','size':'giga',
      'header':box('vertical',[T('ขั้นที่ %d / 7'%(i+1),size='sm',color='#FFFFFF',weight='bold'),T(m['e']+' '+m['w'],size='xl',color='#FFFFFF',weight='bold',margin='sm'),T(m['t'],size='md',color='#FFFFFF')],backgroundColor=m['c'],paddingAll='18px'),
      'body':box('vertical',body,paddingAll='16px'),
      'footer':box('vertical',foot,spacing='sm',paddingAll='12px')}
guide={'type':'flex','altText':'📋 คำแนะนำการเตรียมตัวส่องกล้อง 7 ขั้นตอน (ปัดซ้ายเพื่อดูต่อ)','contents':{'type':'carousel','contents':[guide_bubble(i,m,c) for i,(m,c) in enumerate(zip(d['D'],d['C']))]}}

# symptoms from check.html
src=open('/home/claude/triampep-form/check.html').read()
S=json.loads(re.sub(r"'",'"',src[src.index('const S = [')+10:src.index('];',src.index('const S = ['))+1]))
def sym_bubble(title,sub,color,soft,keys,buttons):
    body=[]
    for s in S:
        if s[0] in keys and s[2]!='อาการอื่น / ไม่แน่ใจ':
            body.append(box('vertical',[box('horizontal',[T(s[1],size='lg',flex=0),T(s[2],size='md',weight='bold',color='#17324D',flex=1)],spacing='md'),
                T('→ '+' · '.join(s[3]),size='sm',color=color,margin='xs',offsetStart='38px')],margin='lg',paddingAll='10px',cornerRadius='12px',backgroundColor='#FFFFFF'))
    return {'type':'bubble','size':'giga',
      'header':box('vertical',[T(title,size='xl',color='#FFFFFF',weight='bold'),T(sub,size='md',color='#FFFFFF')],backgroundColor=color,paddingAll='18px'),
      'body':box('vertical',body,paddingAll='14px',backgroundColor=soft),
      'footer':box('vertical',buttons,spacing='sm',paddingAll='12px')}
B1669={'type':'button','style':'primary','color':'#C8102E','height':'md','action':{'type':'uri','label':'📞 โทร 1669 ทันที','uri':'tel:1669'}}
BASK={'type':'button','style':'primary','color':'#06C755','height':'md','action':{'type':'uri','label':'💬 ถามพยาบาล','uri':ASK}}
sym={'type':'flex','altText':'🚦 อาการผิดปกติ: ดูว่าต้องทำอะไร (ปัดซ้ายเพื่อดูต่อ)','contents':{'type':'carousel','contents':[
  sym_bubble('🚑 โทร 1669 ทันที','ไม่ต้องรอพยาบาลตอบใน LINE','#C8102E','#FFE4E8',['sos'],[B1669]),
  sym_bubble('🔴 อาการหนัก','หยุดดื่มยาระบาย ไปโรงพยาบาลทันที','#D12B4B','#FFF1F3',['red'],[B1669]),
  sym_bubble('🟡 ควรแจ้งพยาบาล','ติดต่อพยาบาล เพื่อรับคำแนะนำ','#C27400','#FFF8EA',['yel'],[BASK]),
  sym_bubble('🟢 พบบ่อย ไม่อันตราย','ดูแลตัวเองได้ ถ้าแย่ลงให้ติดต่อพยาบาล','#16975A','#EDFAF3',['grn'],[BASK])]}}
for n,o in [('guide',guide),('sym',sym)]:
    j=json.dumps(o,ensure_ascii=False,separators=(',',':')); print(n,len(j.encode()))
    open('/home/claude/work/flex_%s.json'%n,'w').write(j)
