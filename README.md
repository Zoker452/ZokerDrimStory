[deepseek_html_20261206_3d2cc2.html](https://github.com/user-attachments/files/35933393/deepseek_html_20261206_3d2cc2.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>ZOKER: Подземелье Первородного</title>
<style>
  body{margin:0;background:#000;display:flex;justify-content:center;align-items:center;height:100vh;overflow:hidden;font-family:'Courier New',monospace;touch-action:none;}
  canvas{border:2px solid #222;image-rendering:pixelated;box-shadow:0 0 40px #003;max-width:100vw;max-height:100vh;}
  #mobile-controls{position:absolute;bottom:0;left:0;width:100%;height:150px;pointer-events:none;display:none;}
  .dpad{position:absolute;bottom:20px;left:20px;width:120px;height:120px;pointer-events:auto;}
  .btn{position:absolute;width:50px;height:50px;background:rgba(255,255,255,0.2);border:2px solid #fff;border-radius:50%;color:#fff;font-size:20px;font-weight:bold;display:flex;justify-content:center;align-items:center;user-select:none;}
  .btn:active{background:rgba(255,255,255,0.5);}
  #btn-up{top:0;left:35px;}
  #btn-down{bottom:0;left:35px;}
  #btn-left{top:35px;left:0;}
  #btn-right{top:35px;right:0;}
  #actions{position:absolute;bottom:20px;right:20px;width:120px;height:120px;pointer-events:auto;}
  #btn-z{bottom:35px;left:0;background:rgba(255,68,102,0.3);}
  #btn-x{bottom:0;left:70px;background:rgba(136,221,255,0.3);}
  #btn-i{top:0;left:35px;background:rgba(255,255,255,0.1);}
</style>
</head>
<body>
<canvas id="g" width="800" height="600"></canvas>

<div id="mobile-controls">
  <div class="dpad">
    <div class="btn" id="btn-up">▲</div>
    <div class="btn" id="btn-down">▼</div>
    <div class="btn" id="btn-left">◀</div>
    <div class="btn" id="btn-right">▶</div>
  </div>
  <div id="actions">
    <div class="btn" id="btn-i">I</div>
    <div class="btn" id="btn-z">Z</div>
    <div class="btn" id="btn-x">X</div>
  </div>
</div>

<script>
const c=document.getElementById('g'),x=c.getContext('2d');
x.imageSmoothingEnabled=false;
const W=800,H=600;

// Определение мобильного устройства
const isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent);
if(isMobile) document.getElementById('mobile-controls').style.display='block';

/* ============ АУДИО ============ */
const A={ctx:null,init(){if(!this.ctx)this.ctx=new(window.AudioContext||window.webkitAudioContext)()},
t(f,tp,d,v=0.08){if(!this.ctx)return;const o=this.ctx.createOscillator(),g=this.ctx.createGain();
o.type=tp;o.frequency.value=f;g.gain.setValueAtTime(v,this.ctx.currentTime);
g.gain.exponentialRampToValueAtTime(0.001,this.ctx.currentTime+d);o.connect(g);g.connect(this.ctx.destination);
o.start();o.stop(this.ctx.currentTime+d)}};
const SFX={blip:()=>A.t(600,'square',0.05,0.04),hit:()=>A.t(120,'sawtooth',0.15,0.08),
slash:()=>A.t(800,'square',0.08,0.04),heal:()=>A.t(1000,'sine',0.2,0.04),
menu:()=>A.t(440,'square',0.03,0.03),buy:()=>A.t(880,'square',0.1,0.05),
df:()=>A.t(300,'sawtooth',0.2,0.1),boss:()=>A.t(150,'sawtooth',0.4,0.12),
save:()=>{A.t(600,'sine',0.15,0.08);setTimeout(()=>A.t(900,'sine',0.15,0.08),150)},spare:()=>A.t(1200,'sine',0.4,0.06),
error:()=>A.t(150,'square',0.3,0.1)};

/* ============ МУЗЫКА ============ */
const Music={
  ctx:null,master:null,theme:null,note:0,next:0,timer:null,muted:false,
  themes:{
    title:{bpm:70,wave:'triangle',notes:[[220,.5],[0,.5],[261.63,.5],[0,.5],[293.66,.5],[0,.5],[261.63,.5],[0,.5],[246.94,.5],[0,.5],[220,.5],[0,.5],[196,1],[0,1]]},
    cave:{bpm:80,wave:'triangle',notes:[[220,.5],[0,.25],[261.63,.25],[0,.25],[329.63,.25],[0,.5],[293.66,.5],[0,.5],[261.63,.5],[0,.5],[220,.5],[0,.25],[196,.25],[0,.25],[220,.25],[0,.5],[164.81,1],[0,1]]},
    caverns:{bpm:70,wave:'sine',notes:[[130.81,.5],[0,.5],[146.83,.5],[0,.5],[174.61,.5],[0,.5],[146.83,.5],[0,.5],[130.81,.5],[0,.5],[116.54,.5],[0,.5],[130.81,1],[0,1]]},
    nest:{bpm:85,wave:'sawtooth',notes:[[146.83,.25],[0,.25],[174.61,.25],[0,.25],[207.65,.25],[0,.25],[174.61,.25],[0,.25],[146.83,.25],[0,.25],[164.81,.25],[0,.25],[196,.25],[0,.25],[164.81,.25],[0,.25],[146.83,.5],[0,.5],[116.54,.5],[0,.5]]},
    city:{bpm:110,wave:'triangle',notes:[[261.63,.25],[329.63,.25],[392,.25],[329.63,.25],[261.63,.5],[0,.25],[220,.25],[246.94,.25],[293.66,.25],[349.23,.25],[293.66,.25],[246.94,.5],[0,.25],[220,.25],[261.63,.25],[329.63,.25],[392,.25],[523.25,.25],[440,.5],[392,.5]]},
    throne:{bpm:90,wave:'sawtooth',notes:[[110,.5],[130.81,.5],[164.81,.5],[110,.5],[87.31,.5],[110,.5],[130.81,.5],[0,.5],[164.81,.5],[146.83,.5],[130.81,.5],[110,.5],[98,1],[0,1]]},
    battle_normal:{bpm:140,wave:'square',notes:[[220,.25],[0,.25],[330,.25],[220,.25],[330,.25],[0,.25],[440,.25],[330,.25],[220,.25],[0,.25],[330,.25],[220,.25],[349.23,.25],[0,.25],[440,.25],[330,.25]]},
    battle_boss:{bpm:160,wave:'sawtooth',notes:[[146.83,.25],[146.83,.25],[174.61,.25],[146.83,.25],[220,.25],[146.83,.25],[261.63,.25],[220,.25],[196,.25],[196,.25],[246.94,.25],[196,.25],[293.66,.25],[196,.25],[349.23,.25],[293.66,.25]]},
    battle_genocide:{bpm:180,wave:'sawtooth',notes:[[220,.125],[0,.125],[220,.125],[0,.125],[261.63,.125],[220,.125],[0,.125],[329.63,.125],[440,.125],[0,.125],[523.25,.125],[0,.125],[392,.125],[440,.125],[0,.125]]},
    victory:{bpm:100,wave:'triangle',notes:[[261.63,.25],[329.63,.25],[392,.25],[523.25,.5],[392,.25],[523.25,.5],[659.25,.5],[783.99,1],[0,.5]]}
  },
  init(){if(this.ctx)return;this.ctx=new(window.AudioContext||window.webkitAudioContext)();
    this.master=this.ctx.createGain();this.master.gain.value=0.05;this.master.connect(this.ctx.destination)},
  play(name){this.init();
    if(this.ctx.state==='suspended')this.ctx.resume();
    if(this.theme===name)return;
    this.theme=name;this.note=0;
    if(!this.themes[name])return;
    this.next=this.ctx.currentTime+0.1;
    if(this.timer)clearInterval(this.timer);
    this.timer=setInterval(()=>this.sched(),25)},
  toggle(){this.muted=!this.muted;if(this.master)this.master.gain.value=this.muted?0:0.05;return this.muted},
  sched(){if(!this.ctx||!this.theme)return;const th=this.themes[this.theme];if(!th)return;
    const spb=60/th.bpm;
    while(this.next<this.ctx.currentTime+0.1){
      const n=th.notes[this.note%th.notes.length];
      if(n[0]>0){const o=this.ctx.createOscillator(),g=this.ctx.createGain();
        o.type=th.wave||'square';o.frequency.value=n[0];
        const d=n[1]*spb;
        g.gain.setValueAtTime(0,this.next);
        g.gain.linearRampToValueAtTime(0.2,this.next+0.01);
        g.gain.exponentialRampToValueAtTime(0.001,this.next+d*0.9);
        o.connect(g);g.connect(this.master);
        o.start(this.next);o.stop(this.next+d)}
      this.next+=n[1]*spb;this.note++}}
};
let lastTheme=null;
function ensureMusic(name){if(lastTheme!==name){lastTheme=name;Music.play(name)}}

/* ============ ВВОД (Клавиатура + Тач) ============ */
let keys={}, pressed={};
function handleKeyDown(code) {
  if(!keys[code]) pressed[code]=true;
  keys[code]=true;
  A.init();Music.init();
  if(Music.ctx&&Music.ctx.state==='suspended')Music.ctx.resume();
}
function handleKeyUp(code) { keys[code]=false; }

window.addEventListener('keydown', e => {
  if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space','Enter'].includes(e.code)) e.preventDefault();
  handleKeyDown(e.code);
});
window.addEventListener('keyup', e => handleKeyUp(e.code));

if(isMobile) {
  const bindBtn = (id, code) => {
    const el = document.getElementById(id);
    el.addEventListener('touchstart', (e) => { e.preventDefault(); handleKeyDown(code); }, {passive:false});
    el.addEventListener('touchend', (e) => { e.preventDefault(); handleKeyUp(code); }, {passive:false});
    el.addEventListener('mousedown', (e) => { e.preventDefault(); handleKeyDown(code); });
    el.addEventListener('mouseup', (e) => { e.preventDefault(); handleKeyUp(code); });
  };
  bindBtn('btn-up','ArrowUp'); bindBtn('btn-down','ArrowDown');
  bindBtn('btn-left','ArrowLeft'); bindBtn('btn-right','ArrowRight');
  bindBtn('btn-z','KeyZ'); bindBtn('btn-x','KeyX');
  bindBtn('btn-i','KeyI');
}

/* ============ ВРАГИ ============ */
const EDATA={
rat:{name:'Инеевый крыс',hp:30,dmg:5,pat:'falling',col:'#8899aa',lore:'Крысы пришли сюда первыми.',talk:['Я просто хотел есть...','Уйди, я не злой.']},
wisp:{name:'Морозный огонёк',hp:25,dmg:4,pat:'horizontal',col:'#aaccff',lore:'Огни — души, что забыли уйти.',talk:['Я — свет. Или был им.','Помни меня.']},
icicle:{name:'Сосулька-летун',hp:20,dmg:6,pat:'falling',col:'#88ddff',lore:'Сосульки падают намеренно.',talk:['Я падаю. Это всё, что я умею.','Лови меня.']},
bat:{name:'Морозная мышь',hp:28,dmg:5,pat:'circular',col:'#666688',lore:'Мыши летят на тепло.',talk:['Тут так холодно...','Можно погреться?']},
crawl:{name:'Ледяной ползун',hp:40,dmg:7,pat:'horizontal',col:'#77aaff',lore:'Ползуны охраняют вход.',talk:['Я страж. Просто страж.','Не проходи... ладно, проходи.']},
pup:{name:'Морозный щенок',hp:35,dmg:6,pat:'homing',col:'#aaddff',lore:'Щенки ласковы.',talk:['Ав!','Погладь меня, пожалуйста!']},
golem_s:{name:'Малый голем',hp:50,dmg:8,pat:'wall',col:'#778899',lore:'Големы из камня и злобы.',talk:['Я... не хотел...','Меня сделали злым.']},
sprite:{name:'Снежный дух',hp:22,dmg:5,pat:'spinning',col:'#ccddff',lore:'Духи танцуют.',talk:['Танец — моя молитва.','Потанцуй со мной.']},
shard:{name:'Кристальный осколок',hp:18,dmg:7,pat:'circular',col:'#88ccff',lore:'Осколок целого.',talk:['Я — часть. Не целое.','Где мои другие?']},
crab:{name:'Пещерный краб',hp:45,dmg:6,pat:'bounce',col:'#6688aa',lore:'Крабы ползут по стенам.',talk:['Щёлк-щёлк.','Я слышу трещины.']},
ice_bug:{name:'Ледяной жук',hp:32,dmg:5,pat:'bounce',col:'#7799aa',lore:'Жуки ползут на свет.',talk:['Свет...','Не гаси его.']},
snowball:{name:'Снежок-катяшка',hp:26,dmg:6,pat:'horizontal',col:'#ddeeff',lore:'Снежки не остановятся.',talk:['Я не могу остановиться.','Помоги мне?']},
brute:{name:'Малый громила',hp:60,dmg:10,pat:'wall',col:'#5577aa',lore:'Стражи глубин.',talk:['Я охраняю.','Но не хочу.']},
spider:{name:'Морозный паук',hp:40,dmg:8,pat:'falling',col:'#8899aa',lore:'Плетут сети из намерений.',talk:['Твои нити — красивые.','Я заплету их.']},
web:{name:'Ткач паутины',hp:35,dmg:6,pat:'homing',col:'#556677',lore:'Прядут из страха.',talk:['Я пряду из твоих снов.','Позволь...']},
giant:{name:'Морозный великан',hp:100,dmg:12,pat:'wall',col:'#7799bb',lore:'Остатки древней расы.',talk:['Я был мал.','Теперь — вот такой.']},
lord_ic:{name:'Сосулечный лорд',hp:55,dmg:10,pat:'falling',col:'#88ddff',lore:'Старейший из них.',talk:['Я — лорд капель.','Уважай.']},
crab_a:{name:'Бронированный краб',hp:70,dmg:8,pat:'bounce',col:'#8899bb',lore:'Бронирован льдом.',talk:['Мой панцирь — мой дом.','Не трогай.']},
knight_f:{name:'Морозный рыцарь',hp:65,dmg:11,pat:'horizontal',col:'#aabbcc',lore:'Служил королю.',talk:['Мой король замёрз.','Я не знаю, кому служить.']},
archer:{name:'Ледяной лучник',hp:45,dmg:9,pat:'homing',col:'#99ccff',lore:'Бьют точно в сердце.',talk:['Я никогда не промахиваюсь.','Кроме одного раза.']},
witch:{name:'Снежная ведьма',hp:50,dmg:10,pat:'spinning',col:'#aabbdd',lore:'Превращают тепло в лёд.',talk:['Хочешь тепла?','У меня его нет.']},
guard_f:{name:'Замёрзший страж',hp:80,dmg:12,pat:'wall',col:'#7799aa',lore:'Не спят. Ждут.',talk:['Я жду уже триста лет.','Ты — мой сменщик?']},
ghost:{name:'Ледяной призрак',hp:42,dmg:9,pat:'homing',col:'#aaccee',lore:'Ищут тело.',talk:['Ты видел моё тело?','Оно было молодым...']},
mirror:{name:'Зеркальный двойник',hp:55,dmg:11,pat:'circular',col:'#ddeeff',lore:'Не умеет любить.',talk:['Я — ты.','Но пустой.']},
frost_w:{name:'Морозный волк',hp:58,dmg:10,pat:'homing',col:'#aabbcc',lore:'Охотятся стаями.',talk:['Моя стая ушла.','Я один.']},
web_sp:{name:'Ткач-паук',hp:50,dmg:8,pat:'falling',col:'#776699',lore:'Паутина для памяти.',talk:['Я помню всех.','И тебя запомню.']},
venom:{name:'Ядовитый паук',hp:45,dmg:10,pat:'homing',col:'#99aa66',lore:'Яд — забвение.',talk:['Я не хочу травить.','Но должен.']},
silk:{name:'Шелкопряд',hp:40,dmg:6,pat:'spinning',col:'#aaaacc',lore:'Ткут нити судьбы.',talk:['Твоя судьба — красивая.','Я её сплёл.']},
widow:{name:'Чёрная вдова',hp:60,dmg:12,pat:'circular',col:'#444455',lore:'Помнят всех.',talk:['Я помню всех мужей.','Ты — не муж.']},
web_l:{name:'Владыка паутины',hp:90,dmg:14,pat:'wall',col:'#665577',lore:'Видел рождение.',talk:['Я был здесь до льда.','Я буду после.']},
sp_king:{name:'Король пауков',hp:85,dmg:13,pat:'falling',col:'#776688',lore:'Первый, кто поселился.',talk:['Я — король.','Но я устал.']},
frost_bug:{name:'Морозный жук',hp:55,dmg:9,pat:'bounce',col:'#7799aa',lore:'Ползут на свет.',talk:['Свет — единственное.','Не забирай.']},
ice_sp:{name:'Сосулечный паук',hp:48,dmg:10,pat:'falling',col:'#88bbdd',lore:'Пьют холод.',talk:['Холод — мой напиток.','Попробуй.']},
cocoon:{name:'Кокон',hp:30,dmg:15,pat:'circular',col:'#554466',lore:'Будущее.',talk:['Я ещё не родился.','Дай мне время.']},
webling:{name:'Паучонок',hp:25,dmg:6,pat:'horizontal',col:'#8888aa',lore:'Безобиден.',talk:['Я маленький.','Не бей.']},
nurse:{name:'Паук-медик',hp:52,dmg:8,pat:'wall',col:'#8899aa',lore:'Лечат. Иногда.',talk:['Раны — моя работа.','Покажи, где болит.']},
spider_t:{name:'Паук-ткач',hp:44,dmg:9,pat:'spinning',col:'#99aabb',lore:'Видит будущее.',talk:['В узорах — будущее.','Я вижу твой конец.']},
frost_g:{name:'Ледяной страж',hp:80,dmg:12,pat:'wall',col:'#aaddff',lore:'Не знают пощады.',talk:['Приказ — приказ.','Но я устал.']},
ice_k:{name:'Ледяной рыцарь',hp:90,dmg:14,pat:'homing',col:'#aabbcc',lore:'Поклялись защищать.',talk:['Клятва — вечна.','А я — нет.']},
champ:{name:'Замёрзший чемпион',hp:110,dmg:15,pat:'wall',col:'#8899bb',lore:'Был героем.',talk:['Я победил всех.','И проиграл себе.']},
cryst:{name:'Владыка кристаллов',hp:100,dmg:13,pat:'circular',col:'#88ccff',lore:'Сердце подземелья.',talk:['Я — сердце.','Без меня — тьма.']},
reaper:{name:'Морозный жнец',hp:95,dmg:16,pat:'homing',col:'#666688',lore:'Забирает души.',talk:['Я не выбираю.','Меня выбрали.']},
titan:{name:'Зимний титан',hp:150,dmg:18,pat:'wall',col:'#7799aa',lore:'Помнит мир до льда.',talk:['Я видел зелень.','Помни её.']},
hydra:{name:'Ледяная гидра',hp:130,dmg:14,pat:'spinning',col:'#aabbdd',lore:'Три змея в одном.',talk:['Мы — трое.','Или одна?']},
dragon:{name:'Ледяной дракон',hp:140,dmg:16,pat:'circular',col:'#88bbdd',lore:'Спит в глубине.',talk:['Я сплю.','Не буди.']},
king_g:{name:'Страж короля',hp:120,dmg:15,pat:'falling',col:'#bbddee',lore:'Последний рубеж.',talk:['Король мёртв.','Я — последний.']},
shadow_f:{name:'Тень мороза',hp:100,dmg:18,pat:'homing',col:'#334455',lore:'Сам страх.',talk:['Я — твой страх.','Посмотри на меня.']},
frost_wiz:{name:'Морозный маг',hp:85,dmg:14,pat:'circular',col:'#99bbdd',lore:'Ищет способ растопить лёд.',talk:['Я ищу огонь.','Ты не огонь.']},
icy_slime:{name:'Ледяной слизень',hp:75,dmg:11,pat:'bounce',col:'#aaccee',lore:'Не злой. Голодный.',talk:['Холод — мой дом.','Я не хочу есть тебя.']},
frozen_hero:{name:'Замёрзший герой',hp:110,dmg:16,pat:'wall',col:'#ccddee',lore:'Он не смог.',talk:['Я шёл как ты.','И застыл.']}
};

/* ============ БОССЫ ============ */
const BOSSES={
crawler:{name:'Ледяной ползун',hp:300,soul:'blue',col:'#77aaff',
 lore:'Ползун был первым стражем. Его ледяной след стёр память у сотен.',mercyTurns:10,
 lines:['* Ледяной ползун: Холод… он не просто убивает. Он стирает память.','* Ледяной ползун: Не иди дальше.','* Ледяной ползун: Замри!'],
 attacks:['spike_trail','falling','horizontal']},
guardian:{name:'Кристаллический страж',hp:500,soul:'orange',col:'#88aaff',
 lore:'Страж хранит кристалл душ. Каждое сохранение — капля.',mercyTurns:20,
 lines:['* Кристаллический страж: Ты хочешь сохранить себя?','* Кристаллический страж: Каждое сохранение — капля твоей души.','* Кристаллический страж: Кристалл помнит… но не прощает.'],
 attacks:['circular','wall','homing']},
spider_queen:{name:'Паук-королева',hp:600,soul:'purple',col:'#aa88cc',
 lore:'Королева пряла нити судьбы подземелья.',mercyTurns:30,
 lines:['* Паук-королева: Паутина ловит намерения.','* Паук-королева: Я знаю, куда ты пойдёшь.','* Паук-королева: Пусть холод заберёт тебя…'],
 attacks:['web_trap','spinning','homing']},
mimic_lord:{name:'Тень-пересмешник',hp:700,soul:'orange',col:'#334455',
 lore:'Пересмешник — эхо прошлых героев.',mercyTurns:40,
 lines:['* Тень-пересмешник: Ты никогда не вернёшься…','* Тень-пересмешник: Твой друг уже мёртв.','* Тень-пересмешник: Мы — эхо твоих ошибок.'],
 attacks:['beam','wall','circular']},
frost:{name:'Истинный мороз',hp:1200,soul:'red',col:'#aaddff',
 lore:'Первый и последний. Боится света.',mercyTurns:999,
 lines:['* Истинный мороз: Ахахаха! Я уничтожу и его мир!','* Истинный мороз: DF мне не помешает!'],
 attacks:['shkval','gaze','homing','wave_lr','wave_ud','diagonal','rotating_laser','bouncing_bullets','snowballs','icicle_rain','wall_close','random_spikes','gravity_well','cross_fire','circle_expand','sniper']},
zoker_df:{name:'ZokerDF (Секретный)',hp:800,soul:'red',col:'#f0f0f0',
 lore:'Первый из Зокеров. Проверит твою силу.',mercyTurns:999,
 lines:['* ZokerDF: Значит, ты узнал секрет...','* ZokerDF: Покажи, чему ты научился!','* ZokerDF: Не сдерживайся!'],
 attacks:['df_slash','df_ice','df_blades','df_laser','df_shield','df_teleport']}
};

/* ============ ПРЕДМЕТЫ ============ */
const ITEMS=[
{id:'warm1',n:'Тёплая вода',t:'heal',v:30,c:'#ffcc88',desc:'Восстанавливает 30 HP'},
{id:'warm2',n:'Горячий чай',t:'heal',v:50,c:'#ffaa66',desc:'Восстанавливает 50 HP'},
{id:'warm3',n:'Слеза первородного',t:'heal',v:999,c:'#fff',desc:'Полностью исцеляет'},
{id:'ice1',n:'Ледяной фиал',t:'heal',v:40,c:'#88ddff',desc:'Восстанавливает 40 HP'},
{id:'ice2',n:'Замёрзший нектар',t:'heal',v:60,c:'#aaddff',desc:'Восстанавливает 60 HP'},
{id:'mana1',n:'Светящийся гриб',t:'mana',v:30,c:'#88ff88',desc:'Восстанавливает ману'},
{id:'mana2',n:'Эссенция маны',t:'mana',v:50,c:'#66ffaa',desc:'Восстанавливает ману'},
{id:'life',n:'Сердце Маны',t:'maxhp',v:20,c:'#ff8888',desc:'+20 к макс. HP'},
{id:'sword1',n:'Ржавый меч',t:'dmg',v:2,c:'#aa8866',desc:'+2 к урону'},
{id:'sword2',n:'Стальной меч',t:'dmg',v:4,c:'#cccccc',desc:'+4 к урону'},
{id:'sword3',n:'Клинок инея',t:'dmg',v:6,c:'#88ddff',desc:'+6 к урону'},
{id:'sword4',n:'Меч правосудия',t:'dmg',v:8,c:'#aaddff',desc:'+8 к урону'}
];

/* ============ ЛОКАЦИИ ============ */
const LOCATIONS=[
{name:'Пещера Входа',bg:'cave',w:1800,h:1200,bgm:'cave',entry:{x:150,y:600},
 city:{x:400,y:100,w:600,h:400,name:'Город Крыс',
  npcs:[
   {x:550,y:280,kind:'npc',name:'Старый крыс',color:'#8899aa',lines:['Мои зубы стёрлись.','Но я помню солнце.','Ты не будешь нас бить?']},
   {x:750,y:300,kind:'npc',name:'Крысёнок',color:'#aabbcc',lines:['Ты пахнешь свежестью.','Значит, ты снаружи.','Расскажи, как там?']},
   {x:900,y:230,kind:'shop',name:'Торговец-крыс',color:'#88aa88',shop:'potion'},
   {x:500,y:400,kind:'save',name:'Кристалл',color:'#88ddff'}
  ]},
 boss:{x:1550,y:200,key:'crawler'},door:{x:1700,y:1050,needBoss:true,next:1},
 enemies:['rat','wisp','icicle','bat','crawl','pup','golem_s','sprite','shard','crab','ice_bug','snowball']},
{name:'Ледяные Глубины',bg:'caverns',w:1800,h:1200,bgm:'caverns',entry:{x:150,y:600},
 city:{x:1050,y:100,w:600,h:400,name:'Лагерь Стражей',
  npcs:[
   {x:1200,y:250,kind:'npc',name:'Страж-ветеран',color:'#7799aa',lines:['Страж не спит.','Ты слышишь шёпот? Это лёд.','Он говорит с теми, кто идёт.']},
   {x:1400,y:300,kind:'npc',name:'Раненый рыцарь',color:'#aabbcc',lines:['Я не смог пройти дальше.','Истинный мороз...','Он был героем.']},
   {x:1550,y:230,kind:'shop',name:'Кузнец',color:'#aa6644',shop:'smith'},
   {x:1150,y:400,kind:'save',name:'Кристалл',color:'#88ddff'}
  ]},
 boss:{x:1550,y:800,key:'guardian'},door:{x:1700,y:1050,needBoss:true,next:2},
 enemies:['brute','spider','web','giant','lord_ic','crab_a','knight_f','archer','witch','guard_f','ghost','mirror','frost_w']},
{name:'Гнездо Пауков',bg:'nest',w:1800,h:1200,bgm:'nest',entry:{x:150,y:600},
 city:{x:400,y:750,w:600,h:350,name:'Паучья Слобода',
  npcs:[
   {x:550,y:850,kind:'npc',name:'Ткачиха',color:'#aa88cc',lines:['Паутина не для ловли.','Она для памяти.','Я помню всех, кто ушёл.']},
   {x:750,y:900,kind:'npc',name:'Кокон-дитя',color:'#ccaaee',lines:['Мама сказала ждать.','Ты подождёшь?','Я ещё не родился.']},
   {x:900,y:800,kind:'shop',name:'Торговец шелком',color:'#aa88aa',shop:'shop'},
   {x:500,y:950,kind:'save',name:'Кристалл',color:'#88ddff'}
  ]},
 boss:{x:1550,y:200,key:'spider_queen'},door:{x:1700,y:1050,needBoss:true,next:3},
 enemies:['web_sp','venom','silk','widow','web_l','sp_king','frost_bug','ice_sp','cocoon','webling','nurse','spider_t']},
{name:'Город Монстров',bg:'city',w:2000,h:1200,bgm:'city',entry:{x:150,y:600},
 city:{x:200,y:150,w:1500,h:900,name:'Город Монстров',
  npcs:[
   {x:400,y:350,kind:'npc',name:'Слизень-старейшина',color:'#88ccaa',lines:['Мы живём здесь веками.','Холод — наш судья.','А ты — кто?']},
   {x:650,y:400,kind:'npc',name:'Скелет-философ',color:'#ddccbb',lines:['Я был таким же, как ты.','Хотел всё исправить.','Теперь я — часть этого места.','Выход есть... смотри на тени.']},
   {x:900,y:350,kind:'npc',name:'Ребёнок-иней',color:'#ccddff',lines:['Ты убьёшь нас?','Пожалуйста, не надо.','Мы не злые.']},
   {x:1100,y:450,kind:'npc',name:'Паук-ткач',color:'#aa88cc',lines:['Я вижу твои нити.','Ты уже сделал выбор.','Геноцид или милосердие?']},
   {x:400,y:750,kind:'shop',name:'Таверна',color:'#aa6644',shop:'inn'},
   {x:650,y:800,kind:'shop',name:'Аптека',color:'#446644',shop:'alchemy'},
   {x:900,y:750,kind:'shop',name:'Кузница',color:'#664422',shop:'smith'},
   {x:1150,y:800,kind:'shop',name:'Дом Снов',color:'#664488',shop:'dream'},
   {x:1400,y:650,kind:'npc',name:'Морозный волк',color:'#aabbcc',lines:['Мои сородичи на тропах.','Они не злые. Голодные.','Пойми их.']},
   {x:1300,y:400,kind:'save',name:'Кристалл',color:'#88ddff'}
  ]},
 boss:{x:1800,y:600,key:'mimic_lord'},door:{x:1950,y:1050,needBoss:true,next:4},
 enemies:[]},
{name:'Ледяной Трон',bg:'throne',w:1800,h:1200,bgm:'throne',entry:{x:150,y:600},
 city:{x:300,y:100,w:600,h:350,name:'Последний Приют',
  npcs:[
   {x:450,y:250,kind:'npc',name:'Замерзший герой',color:'#ccddee',lines:['Я не смог.','Ты — сможешь.','Иди до конца.']},
   {x:650,y:300,kind:'shop',name:'Призрак-торговец',color:'#aaccee',shop:'alchemy'},
   {x:400,y:350,kind:'save',name:'Кристалл',color:'#88ddff'}
  ]},
 boss:{x:1500,y:600,key:'frost'},door:null,
 enemies:['frost_g','ice_k','champ','cryst','reaper','titan','hydra','dragon','king_g','shadow_f','frost_wiz','icy_slime','frozen_hero']}
];

/* ============ СОСТОЯНИЕ ============ */
let state='TITLE',t=0;
let camX=0,camY=0,targetCamX=0,targetCamY=0,shake=0;
const particles=[],dmgNums=[],floatingTexts=[];
let save={inv:[{id:'warm1',count:3},{id:'ice1',count:1}],gold:50,swordLv:1,armorLv:0};
const player={x:150,y:600,vx:0,vy:0,hp:100,maxHp:100,mana:50,maxMana:50,facing:1,walking:false,invuln:0,walkPhase:0,
  level:1,xp:0,xpNext:100,baseDmg:15};
const df={x:80,y:600,facing:1,walking:false,active:true,manaCore:0,walkPhase:0};
let currentLoc=0,bossDefeated=[false,false,false,false,false];
let puzzleSolved=[false,false,false,false,false];
let kills=0,spared=0;
let mapEnemies=[];
let dfTalkTimer=15;
let inventoryOpen=false,invIdx=0,invMsg='',invMsgT=0;
let hasSave=false;

/* ============ СЕКРЕТНЫЙ КОД ============ */
let secretSeq=['3','1','0','5','1','3'];
let seqIdx=0;

/* ============ ГОЛОВОЛОМКА ============ */
const puzzleState = { active:false, x:2, y:2, grid:[], targetCount:4, solvedCount:0, doorNext:0 };

function initPuzzle() {
  puzzleState.grid = [];
  for (let i=0; i<5; i++) {
    puzzleState.grid.push([]);
    for (let j=0; j<5; j++) {
      puzzleState.grid[i].push(false);
    }
  }
  // Случайные 4 плиты
  let placed = 0;
  while (placed < 4) {
    let px = Math.floor(Math.random()*5), py = Math.floor(Math.random()*5);
    if (!puzzleState.grid[py][px]) {
      puzzleState.grid[py][px] = true;
      placed++;
    }
  }
  puzzleState.x = 2; puzzleState.y = 2;
  puzzleState.solvedCount = 0;
}

/* ============ ВВОД ============ */
window.addEventListener('keydown',e=>{
  if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space','Enter'].includes(e.code))e.preventDefault();
  if(!keys[e.code])pressed[e.code]=true;keys[e.code]=true;
  A.init();Music.init();
  if(Music.ctx&&Music.ctx.state==='suspended')Music.ctx.resume();

  if(state==='OVERWORLD' && !inventoryOpen && !bt.active) {
    let digit = null;
    if(e.code.startsWith('Digit')) digit = e.code.replace('Digit','');
    else if(e.code.startsWith('Numpad')) digit = e.code.replace('Numpad','');
    
    if(digit !== null) {
      if(digit === secretSeq[seqIdx]) {
        seqIdx++;
        if(seqIdx === secretSeq.length) {
          seqIdx = 0;
          startBattle({key: 'zoker_df', x: player.x, y: player.y});
        }
      } else {
        seqIdx = (digit === secretSeq[0]) ? 1 : 0;
      }
    }
  }
});
window.addEventListener('keyup',e=>{keys[e.code]=false});

/* ============ УТИЛИТЫ ============ */
const cl=(v,a,b)=>Math.max(a,Math.min(b,v));
const rn=(a,b)=>a+Math.random()*(b-a);
const ri=(a,b)=>Math.floor(rn(a,b+1));
const dist=(x1,y1,x2,y2)=>Math.hypot(x2-x1,y2-y1);
function psh(xx,yy,vx,vy,col,life,size){particles.push({x:xx,y:yy,vx,vy,col,life,maxLife:life,size})}
function burst(xx,yy,n,col,sp=200){for(let i=0;i<n;i++){const a=Math.random()*6.28,s=rn(sp*0.3,sp);psh(xx,yy,Math.cos(a)*s,Math.sin(a)*s,col,rn(0.3,0.8),rn(2,4))}}
function addDmg(xx,yy,txt,col,size=22){dmgNums.push({x:xx,y:yy,txt,col,life:1,size,vy:-80})}
function addFloat(xx,yy,txt,col){floatingTexts.push({x:xx,y:yy,txt,col,life:1.8})}

/* ============ ПРОКАЧКА ============ */
function addXP(amount) {
  player.xp += amount;
  while (player.xp >= player.xpNext) {
    player.xp -= player.xpNext;
    player.level++;
    player.xpNext = Math.floor(player.xpNext * 1.5);
    player.maxHp += 15;
    player.hp += 15;
    player.baseDmg += 3;
    addDmg(player.x, player.y-70, 'УРОВЕНЬ ' + player.level, '#ffee44', 28);
    burst(player.x, player.y-30, 30, '#ffee44', 300);
  }
}

/* ============ СОХРАНЕНИЕ ============ */
function saveGame(){
  const data={
    v:8,loc:currentLoc,x:player.x,y:player.y,
    hp:player.hp,maxHp:player.maxHp,
    inv:save.inv,gold:save.gold,
    swordLv:save.swordLv,armorLv:save.armorLv,
    level:player.level,xp:player.xp,baseDmg:player.baseDmg,
    kills,spared,bossDefeated:bossDefeated.slice(),puzzleSolved:puzzleSolved.slice()
  };
  try{localStorage.setItem('zoker_save',JSON.stringify(data));hasSave=true;return true}catch(e){return false}
}
function loadGame(){
  try{
    const d=localStorage.getItem('zoker_save');
    if(!d)return false;
    const s=JSON.parse(d);
    currentLoc=s.loc||0;
    player.x=s.x||150;player.y=s.y||600;
    player.hp=s.hp||100;player.maxHp=s.maxHp||100;
    player.level=s.level||1;player.xp=s.xp||0;player.baseDmg=s.baseDmg||15;
    save.inv=s.inv||[];save.gold=s.gold||50;
    save.swordLv=s.swordLv||1;save.armorLv=s.armorLv||0;
    kills=s.kills||0;spared=s.spared||0;
    bossDefeated=s.bossDefeated||[false,false,false,false,false];
    puzzleSolved=s.puzzleSolved||[false,false,false,false,false];
    return true;
  }catch(e){return false}
}
function checkSaveExists(){
  try{hasSave=!!localStorage.getItem('zoker_save')}catch(e){hasSave=false}
}

/* ============ ДИАЛОГ ============ */
const dl={active:false,lines:[],cur:0,text:'',ci:0,timer:0,next:'OVERWORLD',cb:null};
function startDlg(lines,next,cb){
  dl.active=true;dl.lines=lines;dl.cur=0;dl.text='';dl.ci=0;dl.timer=0;dl.next=next;dl.cb=cb;state='DIALOG';
}
function updDlg(dt){
  if(!dl.active)return;
  const line=dl.lines[dl.cur];dl.timer+=dt;
  if(dl.timer>0.025&&dl.ci<line.length){dl.ci++;dl.timer=0;if(dl.ci%3===0)SFX.blip()}
  dl.text=line.substring(0,dl.ci);
  if(pressed['KeyZ']||pressed['Enter']){
    if(dl.ci<line.length){dl.ci=line.length;dl.text=line}
    else{dl.cur++;dl.ci=0;if(dl.cur>=dl.lines.length){dl.active=false;state=dl.next;if(dl.cb)dl.cb()}}
  }
}

/* ============ ГОЛОВОЛОМКА ЛОГИКА ============ */
function updatePuzzle(dt){
  if(pressed['Escape'] || pressed['KeyX']){
    puzzleState.active = false;
    state = 'OVERWORLD';
    return;
  }
  
  let moved = false;
  if(pressed['ArrowUp'] || pressed['KeyW']) { puzzleState.y = Math.max(0, puzzleState.y-1); moved=true; }
  if(pressed['ArrowDown'] || pressed['KeyS']) { puzzleState.y = Math.min(4, puzzleState.y+1); moved=true; }
  if(pressed['ArrowLeft'] || pressed['KeyA']) { puzzleState.x = Math.max(0, puzzleState.x-1); moved=true; }
  if(pressed['ArrowRight'] || pressed['KeyD']) { puzzleState.x = Math.min(4, puzzleState.x+1); moved=true; }
  
  if (moved) {
    SFX.menu();
    if (puzzleState.grid[puzzleState.y][puzzleState.x]) {
      puzzleState.grid[puzzleState.y][puzzleState.x] = false;
      puzzleState.solvedCount++;
      SFX.blip();
      if (puzzleState.solvedCount >= 4) {
        SFX.save();
        puzzleSolved[currentLoc] = true;
        puzzleState.active = false;
        state = 'OVERWORLD';
        addFloat(player.x, player.y-70, 'МЕХАНИЗМ ОТКРЫТ!', '#88ffaa');
      }
    }
  }
}

function renderPuzzle(){
  x.fillStyle='#000';
  x.fillRect(0,0,W,H);
  
  drawText('ГОЛОВОЛОМКА', 400, 100, 30, 'center', '#88ddff');
  drawText('Собери все 4 плиты, управляя сердцем (Стрелки / WASD)', 400, 140, 16, 'center', '#fff');
  
  const cell = 60;
  const gridW = 5 * cell;
  const startX = 400 - gridW/2;
  const startY = 200;
  
  for (let i=0; i<5; i++) {
    for (let j=0; j<5; j++) {
      x.fillStyle = '#111';
      x.fillRect(startX + i*cell, startY + j*cell, cell-4, cell-4);
      x.strokeStyle = '#333';
      x.strokeRect(startX + i*cell, startY + j*cell, cell-4, cell-4);
      
      if (puzzleState.grid[j][i]) {
        x.fillStyle = '#88ffaa';
        x.beginPath();
        x.arc(startX + i*cell + cell/2 - 2, startY + j*cell + cell/2 - 2, 10, 0, 6.28);
        x.fill();
      }
    }
  }
  
  const px = startX + puzzleState.x * cell + cell/2 - 2;
  const py = startY + puzzleState.y * cell + cell/2 - 2;
  drawHeart(px - 8, py - 8, 'red', 16);
  
  drawText(`Собрано: ${puzzleState.solvedCount} / 4`, 400, 550, 20, 'center', '#ffee44');
  drawText('[ESC / X] Выйти', 400, 580, 14, 'center', '#666');
}

/* ============ БОЙ ============ */
const bt={active:false,phase:'MENU',mi:0,submi:0,fightBar:0,fightDir:1,
  enemy:null,isBoss:false,bossRef:null,mapRef:null,bullets:[],patternTimer:0,enemyTurnTimer:0,
  box:{x:250,y:320,w:300,h:140},
  soul:{x:400,y:380,mode:'red',speed:4,vy:0,shootCd:0},
  msg:'',msgT:0,bossPhase:1,finalT:0,frostFinal:false,actMenu:false,
  bossAttackIdx:0,checkCount:0, turnsSurvived:0};

const SOUL_COLORS={red:'#ff4466',blue:'#00d8ff',green:'#44ff66',yellow:'#ffee44',purple:'#cc66ff',orange:'#ff8800'};

function startBattle(mapEnemy){
  state='BATTLE';bt.active=true;bt.bullets=[];bt.msg='';bt.msgT=0;bt.mapRef=mapEnemy;
  bt.soul.x=400;bt.soul.y=380;bt.soul.vy=0;bt.bossPhase=1;bt.finalT=0;bt.frostFinal=false;
  bt.actMenu=false;bt.bossAttackIdx=0;bt.checkCount=0;bt.turnsSurvived=0;
  
  const key=mapEnemy.key;
  const isBoss=!!BOSSES[key];
  bt.isBoss=isBoss;
  
  if(isBoss){
    const dmgMul=kills>=10?1.5:1;
    const hpMul=kills>=10?1.5:1;
    bt.enemy={...BOSSES[key],key,hp:Math.floor(BOSSES[key].hp*1.15*hpMul),maxHp:Math.floor(BOSSES[key].hp*1.15*hpMul),dmg:Math.floor(35*dmgMul)};
    bt.bossRef=mapEnemy;
    bt.soul.mode=BOSSES[key].soul; 
    bt.phase='INTRO';
    const lines=[
      `* ${BOSSES[key].name} преграждает путь!`,
      `* ${BOSSES[key].lore}`,
      ...BOSSES[key].lines,
      '* ZokerDF: Осторожно, 452. Следи за цветом души!'
    ];
    startDlg(lines,'BATTLE',()=>{bt.phase='MENU';bt.mi=0;SFX.boss()});
  }else{
    const def=EDATA[key];
    bt.enemy={...def,key,hp:def.hp,maxHp:def.hp};bt.soul.mode='red';
    bt.phase='MENU';bt.mi=0;
  }
}

function updBattle(dt){
  if(bt.isBoss&&bt.enemy){
    const pct=bt.enemy.hp/bt.enemy.maxHp;
    const np=pct<0.33?3:pct<0.66?2:1;
    if(np>bt.bossPhase){bt.bossPhase=np;bt.msg=`* ${bt.enemy.name} усиливается!`;bt.msgT=1.5;shake=10}
  }
  
  if(bt.isBoss&&df.active&&bt.phase==='ENEMY_TURN'&&bt.enemy.key!=='zoker_df'){
    df.manaCore=Math.min(100,df.manaCore+dt*5);
    if(df.manaCore>=100){
      df.manaCore=0;SFX.df();
      if(player.invuln<=0){player.hp-=15;player.invuln=0.5}
      if(bt.enemy)bt.enemy.hp=Math.max(0,bt.enemy.hp-50);
      addDmg(400,340,'DF ЯРОСТЬ!','#ff00ff',24);shake=14;
    }
  }
  
  if(bt.phase==='MENU'){
    if(bt.actMenu){
      const opts=['Check','Talk','Назад'];
      if(pressed['ArrowUp']||pressed['KeyW']){bt.submi=(bt.submi-1+opts.length)%opts.length;SFX.menu()}
      if(pressed['ArrowDown']||pressed['KeyS']){bt.submi=(bt.submi+1)%opts.length;SFX.menu()}
      if(pressed['KeyX']){bt.actMenu=false;bt.mi=1;return}
      if(pressed['KeyZ']||pressed['Enter']){
        if(opts[bt.submi]==='Check'){
          bt.checkCount++;
          const rem=3-bt.checkCount;
          bt.msg=`* ${bt.enemy.name} — HP ${bt.enemy.hp}/${bt.enemy.maxHp}\n* ${bt.enemy.lore}`
            + (rem>0?`\n* (Проверка ${bt.checkCount}/3 — до пощады осталось ${rem})`:'\n* ✦ Враг готов к пощаде! ✦');
          bt.msgT=2.8;bt.actMenu=false;bt.phase='MSG';
        }else if(opts[bt.submi]==='Talk'){
          const talkLine=bt.enemy.talk?bt.enemy.talk[Math.floor(Math.random()*bt.enemy.talk.length)]:'...';
          bt.msg=`* ${bt.enemy.name}: «${talkLine}»`;
          bt.msgT=2;bt.actMenu=false;
          const chance=kills<3?0.6:kills<10?0.3:0.05;
          if(bt.isBoss)bt.msgT=2;
          else if(Math.random()<chance){
            bt.msg+='\n* Враг ушёл с миром!';
            bt.msgT=2.5;bt.phase='SPARE';spared++;addXP(20);
          }else{
            bt.msg+='\n* Враг не слушает.';
            bt.phase='MSG';
          }
        }else{
          bt.actMenu=false;bt.mi=1;
        }
      }
      return;
    }
    
    if(pressed['ArrowLeft']||pressed['KeyA']){if(bt.mi===1)bt.mi=0;else if(bt.mi===3)bt.mi=2;SFX.menu()}
    if(pressed['ArrowRight']||pressed['KeyD']){if(bt.mi===0)bt.mi=1;else if(bt.mi===2)bt.mi=3;SFX.menu()}
    if(pressed['ArrowUp']||pressed['KeyW']){if(bt.mi===2)bt.mi=0;else if(bt.mi===3)bt.mi=1;SFX.menu()}
    if(pressed['ArrowDown']||pressed['KeyS']){if(bt.mi===0)bt.mi=2;else if(bt.mi===1)bt.mi=3;SFX.menu()}
    
    const reqTurns = BOSSES[bt.enemy.key] ? BOSSES[bt.enemy.key].mercyTurns : 999;
    const canSpare = (bt.turnsSurvived >= reqTurns) || (bt.checkCount >= 3 && !bt.isBoss);
    
    if(pressed['KeyZ']||pressed['Enter']){
      if(bt.mi===0){bt.phase='FIGHT';bt.fightBar=0;bt.fightDir=1}
      else if(bt.mi===1){bt.actMenu=true;bt.submi=0}
      else if(bt.mi===2){
        const healIdx=save.inv.findIndex(i=>{const it=ITEMS.find(z=>z.id===i.id);return it&&it.t==='heal'});
        if(healIdx>=0){
          const inv=save.inv[healIdx];const it=ITEMS.find(z=>z.id===inv.id);
          player.hp=Math.min(player.maxHp,player.hp+it.v);SFX.heal();
          inv.count--;if(inv.count<=0)save.inv.splice(healIdx,1);
          bt.msg=`* Использовано: ${it.n} (+${it.v} HP)`;bt.msgT=1.5;
        }else{bt.msg='* Нет лечебных предметов!';bt.msgT=1.2}
        bt.phase='MSG';
      }
      else{
        if(canSpare){
          SFX.spare();
          bt.msg='* ✦ ПОУЩЕНО ✦\n* Враг понял тебя.';
          bt.msgT=2;bt.phase='SPARE';spared++;addXP(50);
        }else if(bt.isBoss){
          bt.msg=`* Нельзя сбежать. Выживи ещё ${reqTurns - bt.turnsSurvived} атак!`;bt.msgT=2;bt.phase='MSG';
        }else{
          bt.msg='* Вы пощадили врага!';bt.msgT=1;bt.phase='SPARE';spared++;addXP(10);
        }
      }
    }
  }
  else if(bt.phase==='FIGHT'){
    bt.fightBar+=bt.fightDir*3*dt*60;
    if(bt.fightBar>100){bt.fightBar=100;bt.fightDir=-1}
    if(bt.fightBar<0){bt.fightBar=0;bt.fightDir=1}
    if(pressed['KeyZ']||pressed['Enter']){
      SFX.slash();
      const d=Math.abs(50-bt.fightBar);
      const base=player.baseDmg + save.swordLv*3;
      const dmg=Math.max(8,Math.floor(base+40-d*0.4));
      bt.enemy.hp-=dmg;bt.msg=`* ${dmg} УРОНА!`;bt.msgT=1.2;
      addDmg(400,250,dmg,'#ffee44',28);shake=6;
      
      if(bt.enemy.key==='frost' && bt.enemy.hp<=0){
        bt.enemy.hp=0;bt.phase='FINAL';bt.finalT=0;
        bt.msg='* Истинный мороз готовит смертельную атаку!';bt.msgT=3;shake=15;
      } else if(bt.enemy.hp<=0){
        bt.phase='WIN';bt.msgT=2;bt.enemy.hp=0;
      } else {
        bt.phase='MSG';
      }
    }
  }
  else if(bt.phase==='MSG'){
    bt.msgT-=dt;
    if(bt.msgT<=0){
      bt.phase='ENEMY_TURN';bt.enemyTurnTimer=6;bt.bullets=[];bt.patternTimer=0;
      
      if(bt.enemy.key==='guardian'){
        bt.soul.mode=Math.random()<0.5?'orange':'red'; 
      }else if(bt.enemy.key==='frost'){
        bt.soul.mode='red';
      }else{
        bt.soul.mode=bt.isBoss?BOSSES[bt.enemy.key].soul:'red';
      }
    }
  }
  else if(bt.phase==='ENEMY_TURN'){
    bt.enemyTurnTimer-=dt;bt.patternTimer+=dt;
    updateSoul(dt);spawnBullets(dt);updateBullets(dt);
    
    if(bt.enemyTurnTimer<=0){
      bt.turnsSurvived++;
      bt.phase='MENU';bt.mi=0;
    }
  }
  else if(bt.phase==='FINAL'){
    bt.finalT+=dt;bt.msgT-=dt;
    if(bt.finalT>2.5&&bt.msgT<=0){
      bt.phase='SACRIFICE';bt.finalT=0;
      startDlg([
        '* Истинный мороз атакует из последних сил!',
        '* ZokerDF бросается наперерез!',
        '* ZokerDF: Прости, что я умру. Спаси свою вселенную…',
        '* Zoker452 (дрожащим голосом): Зачем… фф…',
        '* ZokerDF покрывается льдом и рассыпается.'
      ],'VICTORY',()=>{df.active=false;bossDefeated[4]=true;state='VICTORY'});
    }
  }
  else if(bt.phase==='SPARE'||bt.phase==='WIN'){
    bt.msgT-=dt;
    if(bt.msgT<=0){
      if(bt.enemy.key === 'zoker_df') {
        state='OVERWORLD'; bt.active=false; return;
      }
      if(bt.phase==='WIN'){
        kills++;dropLoot();addXP(bt.enemy.key==='boss'?500:30);
        if(bt.isBoss){const l=LOCATIONS.findIndex(L=>L.boss&&L.boss.key===bt.enemy.key);if(l>=0)bossDefeated[l]=true}
      }
      if(bt.phase==='SPARE'){
        if(bt.isBoss){const l=LOCATIONS.findIndex(L=>L.boss&&L.boss.key===bt.enemy.key);if(l>=0)bossDefeated[l]=true}
      }
      state='OVERWORLD';bt.active=false;
    }
  }
}

function updateSoul(dt){
  const s=bt.soul,b=bt.box;
  if(s.mode==='blue'){
    s.vy+=1100*dt;s.y+=s.vy*dt;
    if(s.y>b.y+b.h-16){s.y=b.y+b.h-16;s.vy=0}
    if((pressed['ArrowUp']||pressed['KeyW']||pressed['Space'])&&Math.abs(s.vy)<1)s.vy=-380;
    if(keys['ArrowLeft']||keys['KeyA'])s.x-=s.speed;
    if(keys['ArrowRight']||keys['KeyD'])s.x+=s.speed;
  }else if(s.mode==='green'){
    if(keys['ArrowLeft']||keys['KeyA'])s.x-=s.speed;
    if(keys['ArrowRight']||keys['KeyD'])s.x+=s.speed;
    s.y=b.y+b.h/2;
  }else if(s.mode==='yellow'||s.mode==='orange'){
    if(keys['ArrowLeft']||keys['KeyA'])s.x-=s.speed;
    if(keys['ArrowRight']||keys['KeyD'])s.x+=s.speed;
    if(keys['ArrowUp']||keys['KeyW'])s.y-=s.speed;
    if(keys['ArrowDown']||keys['KeyS'])s.y+=s.speed;
    s.shootCd-=dt;
    if((pressed['KeyZ']||pressed['Enter'])&&s.shootCd<=0){
      s.shootCd=0.25;
      bt.bullets.push({x:s.x,y:s.y-10,vx:0,vy:-8,w:6,h:14,type:'player_shot',col:s.mode==='orange'?'#ff8800':'#ffee44'});
      SFX.slash();
    }
  }else if(s.mode==='purple'){
    if(keys['ArrowLeft']||keys['KeyA'])s.x-=s.speed;
    if(keys['ArrowRight']||keys['KeyD'])s.x+=s.speed;
    s.y=Math.round((s.y-b.y)/(b.h/3))*(b.h/3)+b.y+b.h/6;
  }else{
    if(keys['ArrowLeft']||keys['KeyA'])s.x-=s.speed;
    if(keys['ArrowRight']||keys['KeyD'])s.x+=s.speed;
    if(keys['ArrowUp']||keys['KeyW'])s.y-=s.speed;
    if(keys['ArrowDown']||keys['KeyS'])s.y+=s.speed;
  }
  s.x=cl(s.x,b.x+10,b.x+b.w-10);
  if(s.mode!=='blue'&&s.mode!=='green')s.y=cl(s.y,b.y+10,b.y+b.h-10);
}

function spawnBullets(dt){
  const b=bt.box;
  
  if(bt.isBoss){
    const attacks=BOSSES[bt.enemy.key].attacks||['falling'];
    const phaseMul=bt.bossPhase===3?0.6:bt.bossPhase===2?0.8:1;
    const rate=2.0*phaseMul;
    if(bt.patternTimer>rate){
      bt.patternTimer=0;
      const atk=attacks[bt.bossAttackIdx%attacks.length];
      bt.bossAttackIdx++;
      executeBossAttack(atk,b);
    }
    return;
  }
  
  const pat=bt.enemy.pat||'falling';
  const rate=0.5;
  if(bt.patternTimer>rate&&Math.random()<0.6){
    bt.patternTimer=0;
    executeEnemyAttack(pat,b);
  }
}

function executeEnemyAttack(pat,b){
  const addBullet = (obj) => {
    obj.warn = 0.8;
    obj.realVx = obj.vx;
    obj.realVy = obj.vy;
    obj.vx = 0; obj.vy = 0;
    bt.bullets.push(obj);
  };
  
  switch(pat){
    case 'falling':
      addBullet({x:rn(b.x,b.x+b.w),y:b.y-10,vx:0,vy:rn(3,5),w:8,h:16,type:'ice',col:'#88ddff'});break;
    case 'horizontal':{
      const L=Math.random()<0.5;
      addBullet({x:L?b.x-10:b.x+b.w+10,y:rn(b.y+10,b.y+b.h-10),vx:L?5:-5,vy:0,w:14,h:8,type:'wave',col:'#aaddff'});break;
    }
    case 'circular':{
      const cx=400,cy=b.y+b.h/2;
      for(let a=0;a<6.28;a+=0.785){
        const sp=2.5;
        addBullet({x:cx,y:cy,vx:Math.cos(a)*sp,vy:Math.sin(a)*sp,w:8,h:8,type:'spark',col:'#ffee44'});
      }
      break;
    }
    case 'homing':
      addBullet({x:rn(b.x,b.x+b.w),y:b.y-10,vx:0,vy:3,homing:true,w:10,h:10,type:'skull',col:'#cc88ff'});break;
    case 'wall':{
      const gap=rn(b.y+20,b.y+b.h-50);
      for(let yy=b.y;yy<b.y+b.h;yy+=25){
        if(yy<gap||yy>gap+50)addBullet({x:b.x-10,y:yy,vx:4,vy:0,w:12,h:20,type:'wall',col:'#8899bb'});
      }
      break;
    }
    case 'spinning':{
      for(let i=0;i<3;i++){
        const a=bt.patternTimer*4+i*2.09;
        addBullet({x:400+Math.cos(a)*40,y:b.y+b.h/2+Math.sin(a)*40,vx:Math.cos(a+1.5)*3,vy:Math.sin(a+1.5)*3,w:8,h:8,type:'orb',col:'#ff88ff'});
      }
      break;
    }
    case 'bounce':
      addBullet({x:rn(b.x,b.x+b.w),y:b.y+20,vx:rn(-5,5),vy:3,bounce:true,w:14,h:14,type:'ball',col:'#aaccff'});break;
  }
}

function executeBossAttack(atk,b){
  const speed=bt.bossPhase===3?1.4:bt.bossPhase===2?1.15:1;
  
  const addBullet = (obj) => {
    obj.warn = 0.8; 
    obj.realVx = obj.vx;
    obj.realVy = obj.vy;
    obj.vx = 0; 
    obj.vy = 0;
    bt.bullets.push(obj);
  };
  
  switch(atk){
    case 'spike_trail':
      for(let i=0;i<4;i++){
        const sx=rn(b.x+20,b.x+b.w-20);
        addBullet({x:sx,y:b.y+b.h-30,vx:0,vy:0,w:14,h:24,type:'spike',col:'#88ddff',life:2,temp:true});
      }
      break;
    case 'falling':
      for(let i=0;i<3;i++)addBullet({x:rn(b.x,b.x+b.w),y:b.y-10-i*30,vx:0,vy:rn(3,5)*speed,w:8,h:16,type:'ice',col:'#88ddff'});
      break;
    case 'horizontal':{
      const L=Math.random()<0.5;
      for(let i=0;i<3;i++)addBullet({x:L?b.x-10-i*40:b.x+b.w+10+i*40,y:rn(b.y+10,b.y+b.h-10),vx:(L?5:-5)*speed,vy:0,w:14,h:8,type:'wave',col:'#aaddff'});
      break;
    }
    case 'circular':{
      const cx=400,cy=b.y+b.h/2;
      for(let a=0;a<6.28;a+=0.523)addBullet({x:cx,y:cy,vx:Math.cos(a)*2.8*speed,vy:Math.sin(a)*2.8*speed,w:8,h:8,type:'spark',col:'#ffee44'});
      break;
    }
    case 'wall':{
      const gap=rn(b.y+20,b.y+b.h-60);
      for(let yy=b.y;yy<b.y+b.h;yy+=25){
        if(yy<gap||yy>gap+50)addBullet({x:b.x-10,y:yy,vx:4*speed,vy:0,w:12,h:20,type:'wall',col:'#8899bb'});
      }
      break;
    }
    case 'homing':
      for(let i=0;i<2;i++)addBullet({x:rn(b.x,b.x+b.w),y:b.y-10-i*30,vx:0,vy:3,homing:true,w:10,h:10,type:'skull',col:'#cc88ff'});
      break;
    case 'web_trap':
      for(let i=0;i<2;i++){
        const wx=rn(b.x+30,b.x+b.w-30),wy=rn(b.y+30,b.y+b.h-30);
        addBullet({x:wx,y:wy,vx:0,vy:0,w:26,h:26,type:'web',col:'#cc88ff',life:3,temp:true});
      }
      break;
    case 'spinning':{
      for(let i=0;i<5;i++){
        const a=(bt.patternTimer*3+i*1.2566);
        addBullet({x:400+Math.cos(a)*50,y:b.y+b.h/2+Math.sin(a)*50,vx:Math.cos(a+1.5)*3.5*speed,vy:Math.sin(a+1.5)*3.5*speed,w:8,h:8,type:'orb',col:'#ff88ff'});
      }
      break;
    }
    case 'beam':{
      const bx=rn(b.x+30,b.x+b.w-30);
      addBullet({x:bx,y:b.y,vx:0,vy:5*speed,w:16,h:b.h,type:'beam',col:'#ffaa66',life:2,temp:true});
      break;
    }
    case 'shkval':
      for(let i=0;i<6;i++)addBullet({x:rn(b.x,b.x+b.w),y:b.y-10-i*20,vx:0,vy:rn(6,9)*speed,w:10,h:20,type:'ice',col:'#aaddff'});
      break;
    case 'gaze':{
      const fromL=Math.random()<0.5;
      addBullet({x:fromL?b.x:b.x+b.w-30,y:b.y,vx:(fromL?4:-4)*speed,vy:0,w:30,h:b.h,type:'gaze',col:'#ff6666',life:10,temp:true});
      break;
    }
    // ZokerDF Attacks
    case 'df_slash':
      for(let i=0;i<4;i++)addBullet({x:b.x-10-i*40,y:rn(b.y+10,b.y+b.h-10),vx:6*speed,vy:0,w:10,h:12,type:'wave',col:'#ffffff'});
      break;
    case 'df_ice':
      for(let i=0;i<3;i++)addBullet({x:rn(b.x,b.x+b.w),y:b.y-10,vx:0,vy:5*speed,w:12,h:20,type:'ice',col:'#aaddff'});
      break;
    case 'df_blades':{
      const cx=400,cy=b.y+b.h/2;
      for(let a=0;a<6.28;a+=0.785)addBullet({x:cx,y:cy,vx:Math.cos(a)*3.5*speed,vy:Math.sin(a)*3.5*speed,w:10,h:10,type:'orb',col:'#aa00ff'});
      break;
    }
    case 'df_laser':{
      addBullet({x:400,y:b.y,vx:0,vy:0,w:40,h:b.h,type:'beam',col:'#ffffff',life:1.5,temp:true});
      break;
    }
    case 'df_shield':{
      addBullet({x:b.x-10,y:b.y+b.h/2,vx:6*speed,vy:0,w:14,h:14,type:'spark',col:'#aaddff'});
      addBullet({x:b.x+b.w+10,y:b.y+b.h/2,vx:-6*speed,vy:0,w:14,h:14,type:'spark',col:'#aaddff'});
      addBullet({x:400,y:b.y-10,vx:0,vy:6*speed,w:14,h:14,type:'spark',col:'#aaddff'});
      break;
    }
    case 'df_teleport':{
      for(let i=0;i<5;i++){
        addBullet({x:rn(b.x,b.x+b.w-20),y:rn(b.y,b.y+b.h-20),vx:0,vy:0,w:20,h:20,type:'spike',col:'#aa00ff',life:1.5,temp:true});
      }
      break;
    }
    // New Frost Attacks (16 Total)
    case 'wave_lr':
      for(let i=0;i<5;i++) addBullet({x: b.x + 10, y: b.y + i*30, vx: 6*speed, vy: 0, w: 10, h: 10, type:'spark', col:'#88ddff'});
      break;
    case 'wave_ud':
      for(let i=0;i<5;i++) addBullet({x: b.x + i*70, y: b.y + 10, vx: 0, vy: 6*speed, w: 10, h: 10, type:'spark', col:'#88ddff'});
      break;
    case 'diagonal':
      for(let i=0;i<5;i++) addBullet({x: b.x, y: b.y + i*30, vx: 4*speed, vy: 4*speed, w: 12, h: 12, type:'wave', col:'#ffffff'});
      break;
    case 'rotating_laser':
      for(let i=0;i<3;i++) {
        const a = (bt.patternTimer + i*2) % 6.28;
        addBullet({x: 400, y: b.y + b.h/2, vx: Math.cos(a)*5*speed, vy: Math.sin(a)*5*speed, w: 15, h: 15, type:'orb', col:'#ff6666'});
      }
      break;
    case 'bouncing_bullets':
      for(let i=0;i<3;i++) addBullet({x: rn(b.x, b.x+b.w), y: rn(b.y, b.y+b.h), vx: rn(-4,4), vy: rn(-4,4), bounce:true, w: 12, h: 12, type:'ball', col:'#aaddff'});
      break;
    case 'snowballs':
      addBullet({x: 400, y: b.y - 10, vx: rn(-3,3), vy: 5*speed, w: 20, h: 20, type:'ice', col:'#ffffff'});
      break;
    case 'icicle_rain':
      for(let i=0;i<8;i++) addBullet({x: b.x + i*35, y: b.y - 20, vx: 0, vy: 8*speed, w: 8, h: 20, type:'ice', col:'#88ddff'});
      break;
    case 'wall_close':
      addBullet({x: b.x, y: b.y, vx: 3*speed, vy: 0, w: 15, h: b.h, type:'beam', col:'#aaaaaa', life: 2});
      addBullet({x: b.x+b.w, y: b.y, vx: -3*speed, vy: 0, w: 15, h: b.h, type:'beam', col:'#aaaaaa', life: 2});
      break;
    case 'random_spikes':
      for(let i=0;i<4;i++) {
        addBullet({x: rn(b.x, b.x+b.w), y: rn(b.y, b.y+b.h), vx: 0, vy: 0, w: 20, h: 20, type:'spike', col:'#ff4466', life: 1.5});
      }
      break;
    case 'gravity_well':
      addBullet({x: 400, y: b.y + b.h/2, vx: 0, vy: 0, w: 40, h: 40, type:'orb', col:'#aa00ff', life: 2});
      break;
    case 'cross_fire':
      addBullet({x: b.x, y: b.y+b.h/2, vx: 6*speed, vy: 0, w: 12, h: 12, type:'spark', col:'#ff8800'});
      addBullet({x: b.x+b.w, y: b.y+b.h/2, vx: -6*speed, vy: 0, w: 12, h: 12, type:'spark', col:'#ff8800'});
      addBullet({x: 400, y: b.y, vx: 0, vy: 6*speed, w: 12, h: 12, type:'spark', col:'#ff8800'});
      addBullet({x: 400, y: b.y+b.h, vx: 0, vy: -6*speed, w: 12, h: 12, type:'spark', col:'#ff8800'});
      break;
    case 'circle_expand':
      for(let a=0; a<6.28; a+=0.785) {
        addBullet({x: 400, y: b.y+b.h/2, vx: Math.cos(a)*3*speed, vy: Math.sin(a)*3*speed, w: 10, h: 10, type:'orb', col:'#88ffaa'});
      }
      break;
    case 'sniper':
      addBullet({x: bt.soul.x, y: b.y, vx: 0, vy: 8*speed, w: 20, h: 20, type:'spike', col:'#ff4466', life: 1.5});
      break;
  }
}

function updateBullets(dt){
  const b=bt.box,s=bt.soul;
  for(let i=bt.bullets.length-1;i>=0;i--){
    const bl=bt.bullets[i];
    if(bl.life!==undefined){
      bl.life-=dt;
      if(bl.life<=0){bt.bullets.splice(i,1);continue}
    }
    
    if(bl.warn>0){
      bl.warn-=dt;
      if(bl.warn<=0){
        bl.vx = bl.realVx !== undefined ? bl.realVx : 0;
        bl.vy = bl.realVy !== undefined ? bl.realVy : 0;
      }
      continue; 
    }
    
    if(bl.homing){
      const dx=s.x-bl.x,dy=s.y-bl.y,d=Math.hypot(dx,dy)||1;
      bl.vx+=dx/d*0.1;bl.vy+=dy/d*0.1;
      const sp=Math.hypot(bl.vx,bl.vy);
      if(sp>3.5){bl.vx*=3.5/sp;bl.vy*=3.5/sp}
    }
    if(bl.vx!==undefined)bl.x+=bl.vx;
    if(bl.vy!==undefined)bl.y+=bl.vy;
    if(bl.type==='player_shot'){
      if(bl.x<bt.enemy.x+80&&bl.x>bt.enemy.x-80&&bl.y<280){
        bt.enemy.hp-=5;bt.bullets.splice(i,1);continue;
      }
    }
    if(bl.bounce){
      if(bl.x<b.x+5||bl.x>b.x+b.w-5)bl.vx*=-1;
      if(bl.y>b.y+b.h-5){bl.vy*=-1;bl.y=b.y+b.h-5}
    }
    if(bl.x<b.x-40||bl.x>b.x+b.w+40||bl.y<b.y-40||bl.y>b.y+b.h+40){bt.bullets.splice(i,1);continue}
    if(bl.type==='player_shot')continue;
    if(bl.x<s.x+8&&bl.x+bl.w>s.x-8&&bl.y<s.y+8&&bl.y+bl.h>s.y-8){
      if(player.invuln<=0){
        const dmg=bt.isBoss?Math.floor(bt.enemy.dmg*0.4)||12:8;
        player.hp-=dmg;player.invuln=1;SFX.hit();shake=8;
        addDmg(s.x,s.y,'-'+dmg,'#ff4466',20);
        bt.bullets.splice(i,1);
        if(player.hp<=0){player.hp=0;state='GAMEOVER'}
      }
    }
  }
  if(player.invuln>0)player.invuln-=dt;
}

function dropLoot(){
  if(Math.random()<0.7){
    const pool=ITEMS.filter(i=>i.t==='heal'||i.t==='mana');
    const it=pool[Math.floor(Math.random()*pool.length)];
    addToInv(it.id);
    addFloat(400,300,'+'+it.n,it.c);
  }
  save.gold+=ri(5,20);
}
function addToInv(id){
  const ex=save.inv.find(i=>i.id===id);
  if(ex)ex.count++;else save.inv.push({id,count:1});
}

/* ============ МИР ============ */
function update(dt){
  t+=dt;
  if(shake>0)shake=Math.max(0,shake-dt*60);
  if(invMsgT>0)invMsgT-=dt;
  if(pressed['KeyM'])Music.toggle();
  
  if(state==='TITLE')ensureMusic('title');
  else if(state==='BATTLE'){
    if(bt.isBoss)ensureMusic(kills>=10?'battle_genocide':'battle_boss');
    else ensureMusic('battle_normal');
  }
  else if(state==='DIALOG'&&dl.next==='BATTLE'){
    if(bt.isBoss)ensureMusic(kills>=10?'battle_genocide':'battle_boss');
    else ensureMusic('battle_normal');
  }
  else if(state==='VICTORY')ensureMusic('victory');
  else if(state==='OVERWORLD'||state==='SHOP'||state==='DIALOG'||state==='PUZZLE')ensureMusic(LOCATIONS[Math.max(0,currentLoc)].bgm);
  else if(state==='GAMEOVER')ensureMusic('caverns');
  
  for(let i=particles.length-1;i>=0;i--){const p=particles[i];p.x+=p.vx*dt;p.y+=p.vy*dt;p.vy+=400*dt;p.life-=dt;if(p.life<=0)particles.splice(i,1)}
  for(let i=dmgNums.length-1;i>=0;i--){const d=dmgNums[i];d.y+=d.vy*dt;d.vy*=0.95;d.life-=dt;if(d.life<=0)dmgNums.splice(i,1)}
  for(let i=floatingTexts.length-1;i>=0;i--){const f=floatingTexts[i];f.y-=30*dt;f.life-=dt;if(f.life<=0)floatingTexts.splice(i,1)}
  
  if(state==='OVERWORLD'&&df.active){
    dfTalkTimer-=dt;
    if(dfTalkTimer<=0){
      dfTalkTimer=25+Math.random()*20;
      const lines=[
        'Твой Меч Правосудия получает уровень!',
        'Ах-х… Мано-ядро болит. Это плата за силу.',
        'Помни, 452 здесь нет. Не ищи его в тенях.',
        'Молодец!',
        'Мои волосы побелели после уничтожения мира.',
        'Клинок из моей руки — тоже Меч правосудия.'
      ];
      addFloat(df.x,df.y-70,lines[Math.floor(Math.random()*lines.length)],'#88ddff');
    }
  }
  
  if(state==='TITLE'){
    checkSaveExists();
    if(pressed['KeyL']&&hasSave){
      if(loadGame()){
        state='OVERWORLD';
        const loc=LOCATIONS[currentLoc];
        df.x=player.x-50;df.y=player.y;
        camX=cl(player.x-400,0,loc.w-W);camY=cl(player.y-300,0,loc.h-H);
        mapEnemies=[];
      }
      return;
    }
    if(pressed['Enter']||pressed['Space']||pressed['KeyZ']){
      startDlg([
        '* Zoker452 (падает из портала): ...где я? Каменный пол, ледяной воздух. Мои раны… я не помню этот зал.',
        '* ZokerDF: Я ZokerDF. Ты похож на меня… такого, каким я был. Отвечай, кто ты?',
        '* Zoker452: Я… Zoker. Не знаю, как здесь очутился. Мы с Дрейком и Зорой шли в последний бой… но больше не помню.',
        '* ZokerDF: Значит, ты — это я из другой реальности. Я первородный. В финальном бою умерли все: Дрейк, Зора… И моя вселенная.',
        '* Zoker452: Я должен вернуться! И исправить всё!',
        '* ZokerDF: Да, там сильные чудовища. Но помни: ты можешь убивать или щадить. Боссы требуют выживания атак для пощады. Погнали?!',
        '* Zoker452: Да!'
      ],'OVERWORLD');
    }
  }
  else if(state==='DIALOG')updDlg(dt);
  else if(state==='PUZZLE')updatePuzzle(dt);
  else if(state==='OVERWORLD'){
    if(inventoryOpen){
      updateInventory(dt);
    }else{
      if(pressed['KeyI']){
        inventoryOpen=true;
        invIdx=0;
        invMsg='';
      } else {
        updateWorld(dt);
      }
    }
  }
  else if(state==='BATTLE')updBattle(dt);
  else if(state==='SHOP')updateShop(dt);
  else if(state==='GAMEOVER'||state==='VICTORY'){
    if(pressed['Enter']||pressed['KeyZ']){
      state='TITLE';player.hp=player.maxHp;player.x=150;player.y=600;df.active=true;df.manaCore=0;
      currentLoc=0;bossDefeated=[false,false,false,false,false];puzzleSolved=[false,false,false,false,false];
      mapEnemies=[];lastTheme=null;dfTalkTimer=15;kills=0;spared=0;
      inventoryOpen=false;
    }
  }
  
  for(const k in pressed)delete pressed[k];
}

function updateInventory(dt){
  if(pressed['KeyX']||pressed['KeyI']){inventoryOpen=false;return}
  if(save.inv.length===0)return;
  if(pressed['ArrowUp']||pressed['KeyW']){invIdx=(invIdx-1+save.inv.length)%save.inv.length;SFX.menu()}
  if(pressed['ArrowDown']||pressed['KeyS']){invIdx=(invIdx+1)%save.inv.length;SFX.menu()}
  if(pressed['KeyZ']||pressed['Enter']){
    const inv=save.inv[invIdx];
    if(!inv)return;
    const item=ITEMS.find(it=>it.id===inv.id);
    if(!item)return;
    if(item.t==='heal'){
      if(player.hp>=player.maxHp){invMsg='* HP уже полное.';invMsgT=1.5;return}
      player.hp=Math.min(player.maxHp,player.hp+item.v);SFX.heal();
      invMsg=`* Использовано: ${item.n} (+${item.v} HP)`;invMsgT=1.5;
      inv.count--;if(inv.count<=0)save.inv.splice(invIdx,1);
      if(invIdx>=save.inv.length)invIdx=Math.max(0,save.inv.length-1);
    }else if(item.t==='mana'){
      player.mana=Math.min(player.maxMana,player.mana+item.v);SFX.heal();
      invMsg=`* Использовано: ${item.n}`;invMsgT=1.5;
      inv.count--;if(inv.count<=0)save.inv.splice(invIdx,1);
      if(invIdx>=save.inv.length)invIdx=Math.max(0,save.inv.length-1);
    }else if(item.t==='maxhp'){
      player.maxHp+=item.v;player.hp+=item.v;
      invMsg=`* ${item.n}: +${item.v} к макс. HP!`;invMsgT=2;
      inv.count--;if(inv.count<=0)save.inv.splice(invIdx,1);
    }else{
      invMsg=`* ${item.n}: ${item.desc||'—'}`;invMsgT=2;
    }
  }
}

function updateWorld(dt){
  const loc=LOCATIONS[currentLoc];
  
  player.walking=false;let mx=0,my=0;
  if(keys['ArrowLeft']||keys['KeyA']){mx-=1;player.facing=-1;player.walking=true}
  if(keys['ArrowRight']||keys['KeyD']){mx+=1;player.facing=1;player.walking=true}
  if(keys['ArrowUp']||keys['KeyW']){my-=1;player.walking=true}
  if(keys['ArrowDown']||keys['KeyS']){my+=1;player.walking=true}
  
  const spd=4;
  player.x=cl(player.x+mx*spd,40,loc.w-40);
  player.y=cl(player.y+my*spd,40,loc.h-40);
  if(player.walking)player.walkPhase+=dt*10;
  
  if(df.active){
    const d=player.x-50-df.x;
    const d2=player.y-df.y;
    df.x+=d*0.08;df.y+=d2*0.08;
    df.walking=Math.abs(d)+Math.abs(d2)>10;
    df.facing=d>0?1:-1;
    if(df.walking)df.walkPhase+=dt*10;
  }
  
  targetCamX=cl(player.x-400,0,loc.w-W);
  targetCamY=cl(player.y-300,0,loc.h-H);
  camX+=(targetCamX-camX)*dt*8;
  camY+=(targetCamY-camY)*dt*8;
  
  if(pressed['KeyZ']){
    if(loc.city){
      for(const npc of loc.city.npcs){
        if(dist(player.x,player.y,npc.x,npc.y)<70){
          if(npc.kind==='shop'){openBuilding(npc);return}
          if(npc.kind==='save'){
            const ok=saveGame();
            if(ok){SFX.save();startDlg(['* Кристалл сохранения пульсирует.','* Твой прогресс записан.','* (Сохранено в этом браузере)'],'OVERWORLD')}
            else startDlg(['* Кристалл молчит.','* Сохранение не удалось.'],'OVERWORLD');
            return;
          }
          const base=npc.lines.slice();
          let extra='';
          if(kills>=10)extra='(Монстр с ужасом смотрит на тебя — он знает о твоих убийствах.)';
          else if(kills>=3)extra='(Монстр насторожен. Он слышал о твоих делах.)';
          else if(spared>=3)extra='(Монстр улыбается тебе. Ты щадил его братьев.)';
          const lines=base.map(l=>'* '+npc.name+': '+l);
          if(extra)lines.push('* '+extra);
          startDlg(lines,'OVERWORLD');
          return;
        }
      }
    }
    
    if(loc.door&&dist(player.x,player.y,loc.door.x,loc.door.y)<70){
      if(!bossDefeated[currentLoc]){startDlg(['* Дверь заперта. Сначала победи босса.'],'OVERWORLD');return}
      if(!puzzleSolved[currentLoc]){
        startDlg(['* Древний механизм перекрывает путь.', '* ZokerDF: Это головоломка. Собери все плиты!'], 'PUZZLE', () => {
          puzzleState.active = true;
          initPuzzle();
        });
        return;
      }
      
      currentLoc=loc.door.next;
      const nl=LOCATIONS[currentLoc];
      player.x=nl.entry.x;player.y=nl.entry.y;
      df.x=player.x-50;df.y=player.y;
      camX=cl(player.x-400,0,nl.w-W);camY=cl(player.y-300,0,nl.h-H);
      mapEnemies=[];
      addFloat(player.x,player.y-70,`→ ${nl.name}`,'#88ddff');
      return;
    }
    if(loc.boss&&dist(player.x,player.y,loc.boss.x,loc.boss.y)<90&&!bossDefeated[currentLoc]){
      startBattle({key:loc.boss.key,x:loc.boss.x,y:loc.boss.y});return;
    }
  }
  
  if(!loc.safe&&loc.enemies.length>0){
    const inCity=loc.city&&player.x>loc.city.x-100&&player.x<loc.city.x+loc.city.w+100&&player.y>loc.city.y-100&&player.y<loc.city.y+loc.city.h+100;
    if(!inCity&&mapEnemies.length<8&&Math.random()<dt*0.5){
      const ekey=loc.enemies[Math.floor(Math.random()*loc.enemies.length)];
      const a=Math.random()*6.28;
      const d=rn(200,500);
      let ex=player.x+Math.cos(a)*d,ey=player.y+Math.sin(a)*d;
      ex=cl(ex,40,loc.w-40);ey=cl(ey,40,loc.h-40);
      if(!(loc.city&&ex>loc.city.x-50&&ex<loc.city.x+loc.city.w+50&&ey>loc.city.y-50&&ey<loc.city.y+loc.city.h+50)){
        mapEnemies.push({key:ekey,x:ex,y:ey,vx:0,vy:0,active:true,wobble:Math.random()*6.28,ph:Math.random()*6.28});
      }
    }
  }
  
  for(const e of mapEnemies){
    if(!e.active)continue;
    const dx=player.x-e.x,dy=player.y-e.y;
    const d=Math.hypot(dx,dy);
    if(d<200){e.vx+=dx/d*0.05;e.vy+=dy/d*0.05}
    else{e.vx+=Math.cos(e.ph+t*0.3)*0.02;e.vy+=Math.sin(e.ph+t*0.3)*0.02}
    const sp=Math.hypot(e.vx,e.vy);
    if(sp>1.2){e.vx*=1.2/sp;e.vy*=1.2/sp}
    e.x+=e.vx;e.y+=e.vy;
    e.x=cl(e.x,40,loc.w-40);e.y=cl(e.y,40,loc.h-40);
  }
  
  for(const e of mapEnemies){
    if(!e.active)continue;
    if(dist(player.x,player.y,e.x,e.y)<50){
      e.active=false;
      mapEnemies=mapEnemies.filter(m=>m.active);
      startBattle({key:e.key,x:e.x,y:e.y});return;
    }
  }
}

/* ============ МАГАЗИН ============ */
const shopState={active:false,building:null,idx:0,options:[],msg:'',msgT:0};
function openBuilding(b){
  shopState.active=true;shopState.building=b;shopState.idx=0;shopState.msg='';shopState.msgT=0;shopState.options=[];
  const type=b.shop;
  const pathMul=kills>=10?1.5:1;
  switch(type){
    case 'potion':case 'shop':{
      const pool=ITEMS.filter(i=>i.t==='heal'||i.t==='mana').slice(0,5);
      shopState.options=pool.map(i=>({label:`${i.n} — ${Math.floor(15*pathMul)}з`,act:()=>{
        if(kills>=10){shopState.msg='* Торговец отказывается. «Убийца...»';shopState.msgT=2;return}
        if(save.gold>=15*pathMul){save.gold-=15*pathMul;addToInv(i.id);SFX.buy();shopState.msg=`* Куплено: ${i.n}`}else shopState.msg='* Не хватает золота';shopState.msgT=1.5
      }}));
      shopState.options.push({label:'Уйти',act:()=>{state='OVERWORLD';shopState.active=false}});
      break;
    }
    case 'smith':{
      shopState.options=[
        {label:`Улучшить меч (50з) → ур.${save.swordLv+1}`,act:()=>{
          if(kills>=10){shopState.msg='* Кузнец молча качает головой.';shopState.msgT=2;return}
          if(save.gold>=50){save.gold-=50;save.swordLv++;SFX.buy();shopState.msg=`* Меч улучшен до ур.${save.swordLv}!`}else shopState.msg='* Не хватает золота';shopState.msgT=1.5
        }},
        {label:`Улучшить броню (30з) → ур.${save.armorLv+1}`,act:()=>{
          if(kills>=10){shopState.msg='* Кузнец молча качает головой.';shopState.msgT=2;return}
          if(save.gold>=30){save.gold-=30;save.armorLv++;SFX.buy();shopState.msg=`* Броня улучшена до ур.${save.armorLv}!`}else shopState.msg='* Не хватает золота';shopState.msgT=1.5
        }},
        {label:'Уйти',act:()=>{state='OVERWORLD';shopState.active=false}}
      ];
      break;
    }
    case 'inn':
      shopState.options=[
        {label:'Отдохнуть (10 золота)',act:()=>{
          if(kills>=10){shopState.msg='* Хозяин боится тебя. Дверь закрыта.';shopState.msgT=2;return}
          if(save.gold>=10){save.gold-=10;player.hp=player.maxHp;SFX.buy();shopState.msg='* HP восстановлено!'}else shopState.msg='* Не хватает золота';shopState.msgT=1.5
        }},
        {label:'Уйти',act:()=>{state='OVERWORLD';shopState.active=false}}
      ];break;
    case 'alchemy':{
      const pool=ITEMS.filter(i=>i.t==='mana'||i.t==='heal'||i.t==='cure').slice(0,5);
      shopState.options=pool.map(i=>({label:`${i.n} — 20з`,act:()=>{
        if(kills>=10){shopState.msg='* Аптекарь прячется за прилавком.';shopState.msgT=2;return}
        if(save.gold>=20){save.gold-=20;addToInv(i.id);SFX.buy();shopState.msg=`* Куплено: ${i.n}`}else shopState.msg='* Не хватает золота';shopState.msgT=1.5
      }}));
      shopState.options.push({label:'Уйти',act:()=>{state='OVERWORLD';shopState.active=false}});
      break;
    }
    case 'dream':shopState.options=[
      {label:'Спать (полное восстановление)',act:()=>{
        if(kills>=10){shopState.msg='* Кошмары не пускают тебя спать.';shopState.msgT=2;return}
        player.hp=player.maxHp;player.mana=player.maxMana;SFX.heal();shopState.msg='* Ты отдохнул. Сон был спокойным.';shopState.msgT=2
      }},
      {label:'Уйти',act:()=>{state='OVERWORLD';shopState.active=false}}
    ];break;
  }
  state='SHOP';
}

function updateShop(dt){
  if(shopState.msgT>0)shopState.msgT-=dt;
  if(pressed['ArrowUp']||pressed['KeyW']){shopState.idx=(shopState.idx-1+shopState.options.length)%shopState.options.length;SFX.menu()}
  if(pressed['ArrowDown']||pressed['KeyS']){shopState.idx=(shopState.idx+1)%shopState.options.length;SFX.menu()}
  if(pressed['KeyZ']||pressed['Enter']){shopState.options[shopState.idx].act()}
  if(pressed['KeyX']){state='OVERWORLD';shopState.active=false}
}

/* ============ РЕНДЕР ============ */
function drawText(txt,xx,yy,size=20,align='left',col='#fff'){
  x.fillStyle=col;x.font=`${size}px "Courier New"`;x.textAlign=align;x.fillText(txt,xx,yy);
}
function wrapText(txt,xx,yy,maxW,lh){
  const lines=txt.split('\n');
  for(const line of lines){
    const words=line.split(' ');let cur='';
    for(let n=0;n<words.length;n++){
      const test=cur+words[n]+' ';
      if(x.measureText(test).width>maxW&&n>0){x.fillText(cur,xx,yy);cur=words[n]+' ';yy+=lh}
      else cur=test;
    }
    x.fillText(cur,xx,yy);yy+=lh;
  }
}

function draw452(px,py,facing,walking,scale=1){
  x.save();x.translate(px,py);x.scale(facing*scale,scale);
  const lo=walking?Math.sin(t*10)*3:0;
  x.fillStyle='rgba(0,0,0,0.4)';x.beginPath();x.ellipse(0,0,14,5,0,0,6.28);x.fill();
  x.fillStyle='#222';x.fillRect(-8,-2+lo,5,10);x.fillRect(3,-2-lo,5,10);
  x.fillStyle='#2a2a2a';x.fillRect(-12,-14,24,14);
  x.fillStyle='#666';x.fillRect(-3,-14,6,14);
  x.fillStyle='#c49a6c';x.fillRect(-11,-22,22,10);
  x.fillStyle='#ffccaa';x.fillRect(-9,-20,18,10);
  x.fillStyle='#fff';x.fillRect(-6,-18,4,3);x.fillRect(2,-18,4,3);
  x.fillStyle='#111';x.fillRect(-8,-10,16,7);
  x.fillStyle='#111';x.fillRect(-14,-22,4,22);x.fillRect(10,-22,4,22);
  x.restore();
}

function drawDF(px,py,facing,walking,scale=1){
  if(!df.active)return;
  x.save();x.translate(px,py);x.scale(facing*scale,scale);
  const lo=walking?Math.sin(t*10)*3:0;
  x.fillStyle='rgba(0,0,0,0.4)';x.beginPath();x.ellipse(0,0,14,5,0,0,6.28);x.fill();
  x.fillStyle='#666';x.fillRect(-8,-2+lo,5,10);x.fillRect(3,-2-lo,5,10);
  x.fillStyle='#f0f0f0';x.fillRect(-12,-14,24,14);
  x.fillStyle='#ccc';x.fillRect(-4,-8,8,6);
  x.fillStyle='#fff';x.fillRect(-11,-24,22,10);
  x.fillStyle='#ffccaa';x.fillRect(-9,-20,18,10);
  x.fillStyle='#fff';x.fillRect(-6,-18,4,3);
  x.fillStyle='#aa00ff';x.fillRect(2,-18,4,3);
  x.fillStyle='#111';x.fillRect(-8,-10,16,7);
  x.fillStyle='#fff';x.fillRect(10,-4,20,3);
  x.fillStyle='#aaddff';x.fillRect(10,-5,20,5);
  x.restore();
}

function drawEnemy(px,py,key,wobble=0){
  const d=EDATA[key];if(!d)return;
  x.save();x.translate(px,py+Math.sin(t*3+wobble)*2);
  const c=d.col;
  x.fillStyle='rgba(0,0,0,0.4)';x.beginPath();x.ellipse(0,10,15,4,0,0,6.28);x.fill();
  if(d.pat==='falling'){x.fillStyle=c;x.beginPath();x.moveTo(0,-16);x.lineTo(12,8);x.lineTo(-12,8);x.closePath();x.fill();x.fillStyle='#fff';x.fillRect(-3,-6,6,3)}
  else if(d.pat==='horizontal'){x.fillStyle=c;x.beginPath();x.ellipse(0,0,15,10,0,0,6.28);x.fill();x.fillStyle='#fff';x.fillRect(-8,-2,4,3);x.fillRect(4,-2,4,3)}
  else if(d.pat==='circular'){x.fillStyle=c;x.beginPath();x.arc(0,0,14,0,6.28);x.fill();x.fillStyle='#000';x.beginPath();x.arc(-5,-3,2,0,6.28);x.fill();x.beginPath();x.arc(5,-3,2,0,6.28);x.fill()}
  else if(d.pat==='homing'){x.fillStyle=c;x.beginPath();x.moveTo(0,-16);x.lineTo(-12,0);x.lineTo(-8,12);x.lineTo(8,12);x.lineTo(12,0);x.closePath();x.fill();x.fillStyle='#f00';x.fillRect(-4,-6,3,3);x.fillRect(2,-6,3,3)}
  else if(d.pat==='wall'){x.fillStyle=c;x.fillRect(-18,-16,36,32);x.fillStyle='#000';x.fillRect(-8,-6,6,3);x.fillRect(2,-6,6,3)}
  else if(d.pat==='spinning'){x.fillStyle=c;x.save();x.rotate(t*3);x.fillRect(-14,-5,28,10);x.fillRect(-5,-14,10,28);x.restore()}
  else if(d.pat==='bounce'){x.fillStyle=c;x.beginPath();x.arc(0,Math.abs(Math.sin(t*3))*-5,13,0,6.28);x.fill()}
  else{x.fillStyle=c;x.fillRect(-12,-12,24,24)}
  x.restore();
}

function drawBoss(px,py,key,phase){
  const b=BOSSES[key];if(!b)return;
  x.save();x.translate(px,py);
  const pulse=Math.sin(t*4)*0.3+0.7;
  
  if(key==='crawler'){
    x.strokeStyle='#0b1b3d';x.lineWidth=6;
    for(let i=0;i<4;i++){
      const a=Math.PI/4 + i*Math.PI/2;
      x.beginPath();
      x.moveTo(0,0);
      x.quadraticCurveTo(Math.cos(a)*80, Math.sin(a)*80, Math.cos(a)*120+Math.sin(t*2+i)*10, Math.sin(a)*120);
      x.stroke();
    }
    x.fillStyle='#0b1b3d';
    for(let i=0;i<5;i++){
      x.save();x.rotate(i*Math.PI*2/5);
      x.beginPath();x.ellipse(0,-40,20,45,0,0,6.28);x.fill();
      x.restore();
    }
    x.fillStyle=`rgba(0,255,255,${pulse})`;
    x.beginPath();x.ellipse(0,0,30,20,0,0,6.28);x.fill();
    x.fillStyle='#fff';
    x.beginPath();x.ellipse(0,0,15,10,0,0,6.28);x.fill();
    
  }else if(key==='guardian'){
    x.fillStyle='#d4af37'; 
    x.fillRect(-20,10,15,40);x.fillRect(5,10,15,40);
    x.fillRect(-30,-40,60,50);
    x.fillRect(-40,-40,15,20);x.fillRect(25,-40,15,20);
    x.fillStyle='#ffdf00';x.fillRect(-15,-70,30,30);
    x.strokeStyle='#1a1a1a';x.lineWidth=2;
    x.beginPath();x.arc(0,-70,18,Math.PI,0);x.stroke();
    for(let i=0;i<5;i++){x.fillStyle='#1a1a1a';x.fillRect(-15+i*8,-80,3,10)}
    x.fillStyle='#b8860b';x.beginPath();x.ellipse(45,-10,25,50,0,0,6.28);x.fill();
    x.fillStyle='#111';x.beginPath();x.ellipse(45,-10,15,35,0,0,6.28);x.fill();
    x.fillStyle='#d4af37';x.save();x.rotate(-0.5);x.fillRect(-70,-20,40,8);x.restore();
    x.fillStyle='#fff';for(let i=0;i<4;i++)x.fillRect(-65+i*10,-25,4,15);
    
  }else if(key==='spider_queen'){
    x.fillStyle='#1a1a1a';x.beginPath();x.ellipse(0,30,60,40,0,0,6.28);x.fill();
    x.strokeStyle='#1a1a1a';x.lineWidth=8;
    for(let i=0;i<4;i++){
      x.beginPath();x.moveTo(-30,20);
      x.lineTo(-80, -20+i*30);x.stroke();
      x.beginPath();x.moveTo(30,20);
      x.lineTo(80, -20+i*30);x.stroke();
    }
    x.fillStyle='#f4c2c2';x.fillRect(-15,-30,30,40);
    x.fillStyle='#2e8b57';x.beginPath();x.moveTo(-15,10);x.lineTo(15,10);x.lineTo(25,40);x.lineTo(-25,40);x.closePath();x.fill();
    x.fillStyle='#ddd';x.fillRect(-10,20,6,6);x.fillRect(4,20,6,6);
    x.fillStyle='#f4c2c2';x.beginPath();x.arc(0,-40,12,0,6.28);x.fill();
    x.fillStyle='#ffd700';x.beginPath();x.moveTo(-15,-50);x.lineTo(0,-65);x.lineTo(15,-50);x.closePath();x.fill();
    
  }else if(key==='mimic_lord'){
    x.fillStyle='#5f7a76'; 
    x.fillRect(-40,40,80,20);
    x.fillRect(-20,-20,40,60);
    x.beginPath();x.arc(0,-30,18,0,6.28);x.fill();
    x.fillRect(-20,-45,40,15);
    x.fillStyle='#4a5f5c';x.fillRect(-10,-5,20,20);
    x.fillStyle='#5f7a76';
    x.beginPath();x.moveTo(-20,-10);x.quadraticCurveTo(-60,-60,-40,40);x.lineTo(-20,40);x.fill();
    x.beginPath();x.moveTo(20,-10);x.quadraticCurveTo(60,-60,40,40);x.lineTo(20,40);x.fill();
    x.fillStyle='#1a1a1a';x.fillRect(-8,-35,4,4);x.fillRect(4,-35,4,4);
    x.fillStyle='#000';x.fillRect(-7,-30,2,8);x.fillRect(5,-30,2,8);
    
  }else if(key==='frost'){
    x.fillStyle='#dddddd';
    x.fillRect(-25,0,18,50);x.fillRect(8,0,18,50);
    x.fillRect(-38,-60,76,60);
    x.fillRect(-55,-50,18,50);x.fillRect(38,-50,18,50);
    x.fillRect(-30,-100,60,40);
    x.fillStyle='#111';x.fillRect(-24,-30,48,30);
    x.fillStyle=phase>=3?`rgba(255,80,80,${pulse})`:`rgba(0,255,255,${pulse})`;
    x.beginPath();x.arc(0,-14,12,0,6.28);x.fill();
    x.beginPath();x.arc(-14,-82,8,0,6.28);x.fill();
    x.beginPath();x.arc(14,-82,8,0,6.28);x.fill();
    x.fillStyle='#dddddd';x.fillRect(-38,-118,13,22);x.fillRect(25,-118,13,22);
  }else if(key==='zoker_df'){
    x.save();
    x.scale(2.5, 2.5);
    x.fillStyle='#666';x.fillRect(-8,-2,5,10);x.fillRect(3,-2,5,10);
    x.fillStyle='#f0f0f0';x.fillRect(-12,-14,24,14);
    x.fillStyle='#ccc';x.fillRect(-4,-8,8,6);
    x.fillStyle='#fff';x.fillRect(-11,-24,22,10);
    x.fillStyle='#ffccaa';x.fillRect(-9,-20,18,10);
    x.fillStyle='#fff';x.fillRect(-6,-18,4,3);
    x.fillStyle='#aa00ff';x.fillRect(2,-18,4,3);
    x.fillStyle='#111';x.fillRect(-8,-10,16,7);
    x.fillStyle='#fff';x.fillRect(10,-4,20,3);
    x.fillStyle='#aaddff';x.fillRect(10,-5,20,5);
    x.restore();
  }
  x.restore();
}

function drawHeart(px,py,mode,size=14){
  const col=SOUL_COLORS[mode]||'#ff4466';
  x.fillStyle=col;
  x.beginPath();
  x.moveTo(px,py+size/4);
  x.quadraticCurveTo(px,py,px+size/2,py);
  x.quadraticCurveTo(px+size,py,px+size,py+size/4);
  x.quadraticCurveTo(px+size,py+size/2,px+size/2,py+size);
  x.quadraticCurveTo(px,py+size/2,px,py+size/4);
  x.fill();
}

function drawBgTop(zoneKey,offsetX,offsetY,w,h){
  const loc=LOCATIONS[currentLoc];
  const theme={
    cave:{top:'#050a18',mid:'#0a1220',bot:'#0d1424',floor:'#1a2a44',wall:'#0a1424',path:'#2a3a5a'},
    caverns:{top:'#0a1428',mid:'#142540',bot:'#1a2a44',floor:'#2a4a8a',wall:'#0a1428',path:'#3a5a9a'},
    nest:{top:'#100a18',mid:'#1a0f28',bot:'#201430',floor:'#4a2a66',wall:'#1a0a28',path:'#5a3a76'},
    city:{top:'#1a0a20',mid:'#2a1428',bot:'#341a2a',floor:'#4a2a3a',wall:'#2a1428',path:'#6a4a5a'},
    throne:{top:'#0a0a1a',mid:'#1a1a2a',bot:'#0a0a14',floor:'#2a3a5a',wall:'#0a0a1a',path:'#3a4a7a'}
  }[loc.bg]||{top:'#000',mid:'#111',bot:'#222',floor:'#333',wall:'#000',path:'#444'};
  
  const g=x.createLinearGradient(0,0,0,H);
  g.addColorStop(0,theme.top);g.addColorStop(0.6,theme.mid);g.addColorStop(1,theme.bot);
  x.fillStyle=g;x.fillRect(0,0,W,H);
  
  x.save();
  const tileSize=80;
  for(let yy=-offsetY%tileSize-tileSize;yy<H+tileSize;yy+=tileSize){
    for(let xx=-offsetX%tileSize-tileSize;xx<W+tileSize;xx+=tileSize){
      const c=((Math.floor((xx+offsetX)/tileSize)+Math.floor((yy+offsetY)/tileSize))%2===0)?theme.floor:theme.path;
      x.fillStyle=c;x.globalAlpha=0.3;x.fillRect(xx,yy,tileSize-2,tileSize-2);
      x.globalAlpha=1;
    }
  }
  x.restore();
  
  for(let i=0;i<20;i++){
    const fx=((i*180-t*20+offsetX*0.3)%(W+200)+W+200)%(W+200)-100;
    const fy=((i*100-t*10+offsetY*0.3)%(H+200)+H+200)%(H+200)-100;
    x.fillStyle='rgba(136,204,255,0.05)';
    x.beginPath();x.arc(fx,fy,30,0,6.28);x.fill();
  }
  
  x.fillStyle=theme.wall;
  x.fillRect(0,0,W,Math.max(0,20-camY));
}

function render(){
  x.fillStyle='#000';x.fillRect(0,0,W,H);
  
  if(state==='TITLE'){
    drawText('ZOKER',W/2,150,72,'center','#aaddff');
    drawText('Подземелье Первородного',W/2,210,28,'center','#88aacc');
    drawText('Вид сверху · Пацифист · Геноцид',W/2,250,14,'center','#556');
    drawText('[Z / Enter] Новая игра',W/2,370,22,'center','#fff');
    if(hasSave)drawText('[L] Продолжить',W/2,410,22,'center','#88ffaa');
    else drawText('[L] Сохранений нет',W/2,410,16,'center','#444');
    drawText('[WASD/Стрелки] ходить  [I] инвентарь  [Z] действие  [M] музыка',W/2,500,13,'center','#666');
    draw452(350,540,1,false,1.2);
    drawDF(450,540,-1,false,1.2);
    return;
  }
  
  if(state==='BATTLE'||(state==='DIALOG'&&dl.next==='BATTLE'))renderBattle();
  else if(state==='SHOP'){renderWorld();renderShop()}
  else if(state==='PUZZLE'){renderWorld();renderPuzzle()}
  else if(state==='GAMEOVER'){
    renderWorld();
    x.fillStyle='rgba(80,0,0,0.7)';x.fillRect(0,0,W,H);
    drawText('ВЫ ПОГИБЛИ',W/2,250,60,'center','#ff4466');
    drawText('[Z] В меню',W/2,380,22,'center','#fff');
  }
  else if(state==='VICTORY'){
    x.fillStyle='#000';x.fillRect(0,0,W,H);
    const gl=x.createRadialGradient(W/2,H/2,50,W/2,H/2,500);
    gl.addColorStop(0,'rgba(136,204,255,0.3)');gl.addColorStop(1,'rgba(0,0,0,0)');
    x.fillStyle=gl;x.fillRect(0,0,W,H);
    drawText('ВСПЫШКА СВЕТА',W/2,150,50,'center','#aaddff');
    if(kills<5){
      drawText('★ ПУТЬ ПАЦИФИСТА ★',W/2,210,24,'center','#88ffaa');
      drawText('Ты щадил монстров. Твоя душа осталась светлой.',W/2,250,18,'center','#88aacc');
    }else{
      drawText('✖ ПУТЬ ГЕНОЦИДА ✖',W/2,210,24,'center','#ff4466');
      drawText('Ты убивал без пощады. Мир запомнит твои руки.',W/2,250,18,'center','#aa5555');
    }
    drawText('Zoker452 уходит в врата...',W/2,310,22,'center','#fff');
    drawText('ZokerDF: «Прости, что я умру. Спаси свою вселенную…»',W/2,350,16,'center','#00d8ff');
    drawText(`Убито: ${kills}   Пощажено: ${spared}`,W/2,400,16,'center','#aaa');
    drawText('[Z] В меню',W/2,470,20,'center','#aaa');
  }
  else renderWorld();
  
  if(state==='DIALOG')renderDialog();
  if(inventoryOpen&&state==='OVERWORLD')renderInventory();
  
  if(state!=='BATTLE'&&!(state==='DIALOG'&&dl.next==='BATTLE')){
    x.save();x.translate(-camX,-camY);
    for(const p of particles){x.globalAlpha=p.life/p.maxLife;x.fillStyle=p.col;x.fillRect(p.x-p.size/2,p.y-p.size/2,p.size,p.size)}
    for(const f of floatingTexts){x.globalAlpha=Math.min(1,f.life);x.fillStyle=f.col;x.font='13px Courier';x.textAlign='center';x.strokeStyle='#000';x.lineWidth=2;x.strokeText(f.txt,f.x,f.y);x.fillText(f.txt,f.x,f.y)}
    x.globalAlpha=1;x.restore();
  }else{
    for(const p of particles){x.globalAlpha=p.life/p.maxLife;x.fillStyle=p.col;x.fillRect(p.x-p.size/2,p.y-p.size/2,p.size,p.size)}
    for(const d of dmgNums){x.globalAlpha=Math.min(1,d.life);x.fillStyle=d.col;x.font=`bold ${d.size}px Courier`;x.textAlign='center';x.strokeStyle='#000';x.lineWidth=3;x.strokeText(d.txt,d.x,d.y);x.fillText(d.txt,d.x,d.y)}
    x.globalAlpha=1;
  }
}

function renderWorld(){
  const loc=LOCATIONS[currentLoc];
  drawBgTop(loc.bg,camX,camY,loc.w,loc.h);
  
  x.save();x.translate(-camX,-camY);
  
  if(loc.city){
    x.fillStyle='rgba(60,40,50,0.5)';
    x.fillRect(loc.city.x,loc.city.y,loc.city.w,loc.city.h);
    x.strokeStyle='#ffddaa';x.lineWidth=3;x.setLineDash([10,10]);
    x.strokeRect(loc.city.x,loc.city.y,loc.city.w,loc.city.h);x.setLineDash([]);
  }
  
  if(loc.door){
    const open=bossDefeated[currentLoc];
    x.fillStyle=open?'#88ddff':'#333';
    x.fillRect(loc.door.x-30,loc.door.y-50,60,80);
    x.strokeStyle=open?'#aaffee':'#555';x.lineWidth=3;x.strokeRect(loc.door.x-30,loc.door.y-50,60,80);
    if(open){
      x.fillStyle=`rgba(200,255,255,${0.3+Math.sin(t*4)*0.2})`;
      x.fillRect(loc.door.x-25,loc.door.y-45,50,70);
    }
    drawText(open?'ВЫХОД →':'🔒',loc.door.x,loc.door.y-60,14,'center',open?'#88ffaa':'#666');
  }
  
  if(loc.boss&&!bossDefeated[currentLoc]){
    drawBoss(loc.boss.x,loc.boss.y,loc.boss.key,1);
    drawText('★ БОСС ★',loc.boss.x,loc.boss.y-130,14,'center','#ff4466');
  }
  
  for(const e of mapEnemies){if(e.active)drawEnemy(e.x,e.y,e.key,e.wobble)}
  
  if(loc.city){
    for(const npc of loc.city.npcs){
      if(npc.kind==='shop'){
        x.fillStyle=npc.color;x.fillRect(npc.x-14,npc.y-20,28,30);
        x.fillStyle='#ffddaa';x.fillRect(npc.x-8,npc.y-30,16,12);
        drawText(npc.name,npc.x,npc.y-38,11,'center','#ffddaa');
      }else if(npc.kind==='save'){
        const pulse=0.5+Math.sin(t*3)*0.5;
        x.fillStyle='#224466';x.fillRect(npc.x-20,npc.y-5,40,15);
        x.fillStyle=`rgba(136,221,255,${0.5+pulse*0.4})`;
        x.beginPath();x.moveTo(npc.x,npc.y-40);x.lineTo(npc.x-12,npc.y-5);x.lineTo(npc.x+12,npc.y-5);x.closePath();x.fill();
        x.strokeStyle='#aaffee';x.lineWidth=2;x.stroke();
        drawText('★ СОХРАНЕНИЕ',npc.x,npc.y-50,11,'center','#88ddff');
      }else{
        x.fillStyle='rgba(0,0,0,0.4)';x.beginPath();x.ellipse(npc.x,npc.y+10,14,4,0,0,6.28);x.fill();
        x.fillStyle=npc.color;x.fillRect(npc.x-12,npc.y-16,24,26);
        x.fillStyle='#fff';x.fillRect(npc.x-7,npc.y-10,4,4);x.fillRect(npc.x+3,npc.y-10,4,4);
        x.fillStyle='#fff';x.font='11px Courier';x.textAlign='center';
        x.fillText(npc.name,npc.x,npc.y-22);
      }
      if(dist(player.x,player.y,npc.x,npc.y)<70){
        x.fillStyle='#ffee88';x.font='12px Courier';x.textAlign='center';
        x.fillText('[Z]',npc.x,npc.y+30);
      }
    }
  }
  
  drawDF(df.x,df.y,df.facing,df.walking);
  draw452(player.x,player.y,player.facing,player.walking);
  
  for(const p of particles){x.globalAlpha=p.life/p.maxLife;x.fillStyle=p.col;x.fillRect(p.x-p.size/2,p.y-p.size/2,p.size,p.size)}
  for(const f of floatingTexts){x.globalAlpha=Math.min(1,f.life);x.fillStyle=f.col;x.font='13px Courier';x.textAlign='center';x.strokeStyle='#000';x.lineWidth=2;x.strokeText(f.txt,f.x,f.y);x.fillText(f.txt,f.x,f.y)}
  x.globalAlpha=1;
  
  x.restore();
  
  // HUD
  x.fillStyle='rgba(0,0,0,0.6)';x.fillRect(15,15,320,165);
  drawText(`Zoker452  LV ${player.level}`,25,35,16,'left','#fff');
  drawText(`HP ${player.hp}/${player.maxHp}`,25,55,14,'left','#ff8888');
  x.fillStyle='#300';x.fillRect(25,58,290,6);
  x.fillStyle='#ff4466';x.fillRect(25,58,290*player.hp/player.maxHp,6);
  
  drawText(`XP ${player.xp}/${player.xpNext}`,25,80,12,'left','#88ddff');
  x.fillStyle='#003';x.fillRect(25,83,290,4);
  x.fillStyle='#00d8ff';x.fillRect(25,83,290*player.xp/player.xpNext,4);

  drawText(`Золото: ${save.gold}  Меч ур.${save.swordLv}  Броня ур.${save.armorLv}`,25,105,13,'left','#ffddaa');
  
  const path=kills>=10?'ГЕНОЦИД':kills>=3?'СМЕШАННЫЙ':'ПАЦИФИСТ';
  const pathColor=kills>=10?'#ff4466':kills>=3?'#ffaa44':'#88ffaa';
  drawText(`Путь: ${path}`,25,125,14,'left',pathColor);
  drawText(`Убито: ${kills}   Пощажено: ${spared}`,25,143,12,'left','#aaa');
  drawText('[I] Инвентарь',25,163,12,'left','#88ddff');
  
  let iy=185;
  for(const it of save.inv.slice(0,4)){
    const item=ITEMS.find(tt=>tt.id===it.id);if(!item)continue;
    x.fillStyle=item.c;x.fillRect(15,iy-10,10,10);
    drawText(`${item.n} x${it.count}`,32,iy,11,'left','#ccc');
    iy+=16;
  }
  
  x.fillStyle='rgba(0,0,0,0.5)';x.fillRect(W-260,15,245,25);
  drawText(`${currentLoc+1}/${LOCATIONS.length}: ${loc.name}`,W-250,32,12,'left','#aaddff');
  
  if(Music.muted)drawText('[M] MUSIC OFF',W-100,60,10,'right','#666');
}

function renderBattle(){
  const loc=LOCATIONS[Math.max(0,currentLoc)];
  drawBgTop(loc.bg,0,0,W,H);
  
  x.fillStyle='rgba(0,0,0,0.7)';x.fillRect(0,0,W,120);
  drawText(`Zoker452  ${kills>=10?'[ГЕНОЦИД]':''}`,50,40,20,'left',kills>=10?'#ff4466':'#fff');
  drawText(`HP ${player.hp}/${player.maxHp}`,50,68,16,'left','#ff8888');
  x.fillStyle='#300';x.fillRect(50,78,200,8);
  x.fillStyle='#ff4466';x.fillRect(50,78,200*player.hp/player.maxHp,8);
  
  if(bt.enemy){
    drawText(bt.enemy.name,750,40,18,'right','#aaddff');
    drawText(`HP ${Math.max(0,bt.enemy.hp)}/${bt.enemy.maxHp}`,750,68,14,'right','#88ccff');
    x.fillStyle='#003';x.fillRect(500,78,250,8);
    x.fillStyle='#00d8ff';x.fillRect(500,78,250*Math.max(0,bt.enemy.hp)/bt.enemy.maxHp,8);
    if(bt.isBoss)drawText(`Фаза ${bt.bossPhase}`,750,105,12,'right','#88aacc');
    
    if(bt.isBoss&&df.active&&bt.enemy.key!=='zoker_df'){
      x.fillStyle='#111';x.fillRect(50,100,200,8);
      const coreCol=df.manaCore>70?'#ff4466':'#cc88ff';
      x.fillStyle=coreCol;x.fillRect(50,100,200*df.manaCore/100,8);
      drawText('DF Мано-ядро',50,96,10,'left',coreCol);
    }
    
    if(bt.turnsSurvived>0 && BOSSES[bt.enemy.key]){
      const req = BOSSES[bt.enemy.key].mercyTurns;
      drawText(`Выживание: ${bt.turnsSurvived}/${req === 999 ? '???' : req}`,700,105,11,'right',bt.turnsSurvived >= req ?'#88ffaa':'#ffee44');
    }
  }
  
  if(bt.enemy){
    if(bt.isBoss)drawBoss(400,260,bt.enemy.key,bt.bossPhase);
    else drawEnemy(400,260,bt.enemy.key,0);
  }
  
  if(bt.phase==='MENU'){
    if(bt.actMenu){
      x.strokeStyle='#fff';x.lineWidth=3;x.strokeRect(50,420,700,150);
      drawText('* ACT',400,455,20,'center','#ffee44');
      const opts=['Check','Talk','Назад'];
      opts.forEach((o,i)=>{
        const oy=485+i*22;
        drawText(o,400,oy,18,'center',bt.submi===i?'#ffee44':'#fff');
        if(bt.submi===i)drawHeart(300,oy-12,'red',12);
      });
    }else{
      x.strokeStyle='#fff';x.lineWidth=3;x.strokeRect(50,420,700,150);
      const reqTurns = BOSSES[bt.enemy.key] ? BOSSES[bt.enemy.key].mercyTurns : 999;
      const canSpare = (bt.turnsSurvived >= reqTurns) || (bt.checkCount >= 3 && !bt.isBoss);
      
      const opts=['FIGHT','ACT','ITEM',canSpare?'SPARE ✦':'MERCY'];
      for(let i=0;i<4;i++){
        const ox=150+(i%2)*250,oy=460+Math.floor(i/2)*50;
        const col=i===3&&canSpare?'#88ffaa':bt.mi===i?'#ffee44':'#fff';
        drawText(opts[i],ox,oy,22,'center',col);
        if(bt.mi===i)drawHeart(ox-60,oy-14,'red',12);
      }
    }
  }
  else if(bt.phase==='FIGHT'){
    x.strokeStyle='#fff';x.lineWidth=3;x.strokeRect(50,420,700,150);
    drawText('Нажми [Z] в центре!',400,455,18,'center','#fff');
    x.strokeStyle='#fff';x.lineWidth=2;x.strokeRect(100,490,600,30);
    x.fillStyle='rgba(255,255,255,0.15)';x.fillRect(350,490,100,30);
    x.fillStyle='#ff4466';x.fillRect(100+(bt.fightBar/100)*600,480,8,50);
  }
  else if(['MSG','ENEMY_TURN','FINAL','SACRIFICE','SPARE','WIN'].includes(bt.phase)){
    const b=bt.box;
    x.strokeStyle='#fff';x.lineWidth=3;x.strokeRect(b.x,b.y,b.w,b.h);
    x.fillStyle='#000';x.fillRect(b.x+3,b.y+3,b.w-6,b.h-6);
    
    if(bt.phase==='ENEMY_TURN'){
      for(const bl of bt.bullets){
        const col=bl.col||'#88ddff';
        
        if (bl.warn > 0) {
          x.fillStyle = 'rgba(255,0,0,0.5)';
          x.fillRect(bl.x, bl.y, bl.w, bl.h);
          x.strokeStyle = '#fff';
          x.lineWidth = 2;
          x.strokeRect(bl.x, bl.y, bl.w, bl.h);
          x.fillStyle = '#fff';
          x.font = 'bold 14px Courier';
          x.textAlign = 'center';
          x.fillText('!', bl.x + bl.w/2, bl.y + bl.h/2 + 5);
          continue;
        }
        
        if(bl.type==='spark'||bl.type==='skull'||bl.type==='orb'){
          x.fillStyle=col;x.beginPath();x.arc(bl.x+bl.w/2,bl.y+bl.h/2,bl.w/2,0,6.28);x.fill();
        }else if(bl.type==='web'){
          x.fillStyle=col;x.globalAlpha=0.6;x.beginPath();x.arc(bl.x+bl.w/2,bl.y+bl.h/2,bl.w/2,0,6.28);x.fill();x.globalAlpha=1;
          x.strokeStyle=col;x.lineWidth=1;
          x.beginPath();x.moveTo(bl.x+bl.w/2-13,bl.y+bl.h/2);x.lineTo(bl.x+bl.w/2+13,bl.y+bl.h/2);x.stroke();
          x.beginPath();x.moveTo(bl.x+bl.w/2,bl.y+bl.h/2-13);x.lineTo(bl.x+bl.w/2,bl.y+bl.h/2+13);x.stroke();
        }else if(bl.type==='beam'){
          x.fillStyle=col;x.globalAlpha=0.7;x.fillRect(bl.x,bl.y,bl.w,bl.h);x.globalAlpha=1;
          x.strokeStyle='#fff';x.lineWidth=2;x.strokeRect(bl.x,bl.y,bl.w,bl.h);
        }else if(bl.type==='gaze'){
          x.fillStyle=col;x.globalAlpha=0.5+Math.sin(t*15)*0.2;x.fillRect(bl.x,bl.y,bl.w,bl.h);x.globalAlpha=1;
          x.strokeStyle='#fff';x.lineWidth=2;
          for(let yy=bl.y;yy<bl.y+bl.h;yy+=20)x.strokeRect(bl.x,yy,bl.w,10);
        }else if(bl.type==='spike'){
          x.fillStyle=col;
          x.beginPath();x.moveTo(bl.x+bl.w/2,bl.y);x.lineTo(bl.x,bl.y+bl.h);x.lineTo(bl.x+bl.w,bl.y+bl.h);x.closePath();x.fill();
          x.strokeStyle='#fff';x.lineWidth=1;x.stroke();
        }else if(bl.type==='ice'){
          x.fillStyle=col;x.fillRect(bl.x,bl.y,bl.w,bl.h);
          x.fillStyle='#fff';x.fillRect(bl.x+bl.w/2-1,bl.y+2,2,bl.h-4);
        }else{
          x.fillStyle=col;x.fillRect(bl.x,bl.y,bl.w,bl.h);
        }
      }
      if(player.invuln<=0||Math.floor(t*20)%2===0)drawHeart(bt.soul.x,bt.soul.y,bt.soul.mode,14);
      drawText(`Душа: ${bt.soul.mode.toUpperCase()}`,b.x,b.y-10,12,'left',SOUL_COLORS[bt.soul.mode]);
      
      if(bt.isBoss){
        const attacks=BOSSES[bt.enemy.key].attacks;
        const nextIdx=bt.bossAttackIdx%attacks.length;
        const names={spike_trail:'Шипы',falling:'Сосульки',horizontal:'Волны',circular:'Залп',wall:'Стена',homing:'Погоня',web_trap:'Паутина',spinning:'Вихрь',beam:'Луч',shkval:'Шквал',gaze:'Взгляд',df_slash:'Клинки',df_ice:'Сосульки',df_blades:'Сферы',df_laser:'Лазер',df_shield:'Щит',df_teleport:'Телепорт',
        wave_lr:'Волна LR', wave_ud:'Волна UD', diagonal:'Диагональ', rotating_laser:'Вращение', bouncing_bullets:'Отскок', snowballs:'Снежки', icicle_rain:'Дождь', wall_close:'Стены', random_spikes:'Хаос', gravity_well:'Гравитация', cross_fire:'Крест', circle_expand:'Круг', sniper:'Снайпер'};
        drawText(`След: ${names[attacks[nextIdx]]||'?'}`,b.x+b.w,b.y-10,11,'right','#ff8888');
      }
    }
    else if(bt.phase==='FINAL'){
      x.fillStyle='rgba(255,255,255,'+(Math.sin(t*10)*0.3+0.3)+')';x.fillRect(0,0,W,H);
      drawText('* Смертельная атака готовится!',400,360,20,'center','#ff4466');
    }
    else if(bt.phase==='SACRIFICE'){
      drawText('DF закрывает тебя собой!',400,400,20,'center','#00d8ff');
    }
    else if(bt.phase==='SPARE'){
      drawText('* ✦ ПОУЩЕНО ✦',400,380,26,'center','#88ffaa');
    }
    else if(bt.phase==='WIN'){
      drawText(kills>=10?'* ТЫ УБИЛ.':'* УБИЙСТВО.',400,380,24,'center',kills>=10?'#ff4466':'#fff');
    }
    
    if(bt.msg)drawText(bt.msg,400,560,13,'center','#fff');
  }
}

function renderDialog(){
  x.fillStyle='#000';x.fillRect(50,420,700,150);
  x.strokeStyle='#fff';x.lineWidth=3;x.strokeRect(50,420,700,150);
  x.fillStyle='#fff';x.font='16px "Courier New"';x.textAlign='left';
  wrapText(dl.text,80,465,640,22);
  drawText('[Z] далее',720,540,12,'right','#666');
}

function renderInventory(){
  x.fillStyle='rgba(0,0,0,0.85)';x.fillRect(0,0,W,H);
  x.strokeStyle='#88ddff';x.lineWidth=3;x.strokeRect(80,80,640,440);
  drawText('🎒 ИНВЕНТАРЬ',400,125,26,'center','#88ddff');
  drawText(`HP: ${player.hp}/${player.maxHp}    Золото: ${save.gold}`,400,160,16,'center','#fff');
  drawText('─'.repeat(38),400,180,14,'center','#333');
  
  if(save.inv.length===0){
    drawText('(пусто)',400,300,18,'center','#666');
  }else{
    save.inv.forEach((inv,i)=>{
      const item=ITEMS.find(it=>it.id===inv.id);
      if(!item)return;
      const y=205+i*32;
      x.fillStyle=item.c;x.fillRect(160,y-12,16,16);
      const col=i===invIdx?'#ffee44':'#fff';
      drawText(`${item.n}  x${inv.count}`,200,y,16,'left',col);
      if(i===invIdx){
        drawHeart(140,y-12,'red',14);
        drawText(item.desc||'',700,y,12,'right','#88ddff');
      }
    });
  }
  
  if(invMsgT>0)drawText(invMsg,400,520,14,'center','#88ff88');
  drawText('[↑↓] выбор  [Z] использовать  [I/X] закрыть',400,555,12,'center','#666');
}

function renderShop(){
  x.fillStyle='rgba(0,0,0,0.88)';x.fillRect(0,0,W,H);
  const b=shopState.building;
  x.strokeStyle='#ffddaa';x.lineWidth=3;x.strokeRect(80,80,640,440);
  drawText(b.name,400,130,28,'center','#ffddaa');
  if(kills>=10)drawText('* «Мы закрыты. Уходи, убийца.»',400,165,16,'center','#ff4466');
  
  shopState.options.forEach((opt,i)=>{
    const y=210+i*42;
    drawText(opt.label,400,y,17,'center',i===shopState.idx?'#ffee44':'#fff');
    if(i===shopState.idx)drawHeart(180,y-13,'red',13);
  });
  
  drawText(`Золото: ${save.gold}`,700,540,16,'right','#ffddaa');
  if(shopState.msgT>0)drawText(shopState.msg,400,490,15,'center','#88ff88');
  drawText('[↑↓] выбор  [Z] выбрать  [X] выйти',400,570,12,'center','#666');
}

/* ============ ЦИКЛ ============ */
let lastT=performance.now();
function loop(now){
  const dt=Math.min(0.05,(now-lastT)/1000);
  lastT=now;
  if(shake>0){x.save();x.translate(rn(-shake,shake),rn(-shake,shake))}
  update(dt);render();
  if(shake>0)x.restore();
  requestAnimationFrame(loop);
}
checkSaveExists();
requestAnimationFrame(loop);
</script>
</body>
</html>
