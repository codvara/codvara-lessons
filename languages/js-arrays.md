<!-- JavaScript: filter وmap وreduce على قائمة حقيقية — https://codvara.blogspot.com/2026/12/js-arrays.html -->

**lessons.js**
```javascript
const lessons = [
  { title: "الحلقات", minutes: 27, section: "أساسيات" },
  { title: "المتغيرات", minutes: 30, section: "أساسيات" },
  { title: "Node.js", minutes: 34, section: "ويب" },
  { title: "grep", minutes: 24, section: "أدوات" },
];
```

**bash**
```bash
node -e "const lessons=[{title:'الحلقات',minutes:27},{title:'المتغيرات',minutes:30},{title:'Node.js',minutes:34},{title:'grep',minutes:24}]; const long=lessons.filter(l=>l.minutes>=27); console.log('عدد الدروس الطويلة:', long.length);"
```

**bash**
```bash
node -e "const long=[{title:'الحلقات'},{title:'المتغيرات'},{title:'Node.js'}]; console.log('عناوينها:', long.map(l=>l.title).join(' | '));"
```

**bash**
```bash
node -e "const m=[27,30,34,24]; console.log('مجموع الدقائق:', m.reduce((sum,x)=>sum+x,0));"
```

**bash**
```bash
node -e "const s=['أساسيات','أساسيات','ويب','أدوات']; const o={}; for(const x of s){o[x]=(o[x]||0)+1;} console.log('لكل قسم:', JSON.stringify(o));"
```

**bash**
```bash
node -e "const l=[{minutes:27},{minutes:30},{minutes:34},{minutes:24}]; console.log('هل كلها أرقام؟', l.every(x=>typeof x.minutes==='number')); console.log('هل فيها أقل من 25؟', l.some(x=>x.minutes<25));"
```

**bash**
```bash
node -e "const nums=[1,10,2,25,3]; console.log('default sort:', nums.slice().sort().join(',')); console.log('numeric sort:', nums.slice().sort((a,b)=>a-b).join(','));"
```

**bash**
```bash
node -e "
const lessons=[
 {title:'الحلقات',section:'أساسيات'},
 {title:'المتغيرات',section:'أساسيات'},
 {title:'Node.js',section:'ويب'},
 {title:'grep',section:'أدوات'}];
const out=lessons.filter(l=>l.section==='أساسيات').map(l=>l.title).sort((a,b)=>a.localeCompare(b,'ar'));
console.log(out.join(' | '));
"
```
