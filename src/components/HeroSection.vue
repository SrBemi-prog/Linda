<template>
  <section id="hero" class="hero">
    <canvas ref="canvasRef" class="hero-canvas" aria-hidden="true"></canvas>
    <div class="hero-overlay" aria-hidden="true"></div>

    <div class="hero-inner">
      <!-- ── Columna izquierda ── -->
      <div class="hero-left">
        <div class="eyebrow">
          <span class="edot"></span>
          <span class="etxt">open to work · santiago, chile</span>
        </div>
        <h1>
          <span class="h-line1">Código con intención.</span>
          <span class="h-line2">Interfaces con identidad.</span>
        </h1>
        <p class="hero-desc">
          Soy Kristal Fincheira, desarrolladora fullstack que construye
          productos digitales con propósito — donde la lógica y la estética
          se encuentran.
        </p>
        <div class="hero-quote">"No solo funciona. Se siente bien."</div>
        <div class="hero-btns">
          <button class="btn-neon" @click="scrollTo('proyectos')">
            Ver mi trabajo
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
              <path d="M5 12h14M12 5l7 7-7 7"/>
            </svg>
          </button>
          <a href="/cv.pdf" download class="btn-ghost">Descargar CV</a>
        </div>
        <div class="hero-stats">
          <div class="stat"><span class="stat-n">2<sup>+</sup></span><span class="stat-l">años exp.</span></div>
          <div class="stat-div"></div>
          <div class="stat"><span class="stat-n">10<sup>+</sup></span><span class="stat-l">proyectos</span></div>
          <div class="stat-div"></div>
          <div class="stat"><span class="stat-n stack">Full<em>Stack</em></span><span class="stat-l">perfil</span></div>
        </div>
      </div>

      <!-- ── Columna derecha: foto + card ── -->
      <div class="hero-right">

        <!-- Foto flotante -->
        <div class="photo-wrap" @mouseenter="showMsg = true" @mouseleave="showMsg = false">
          <div class="photo-glow"></div>
          <img src="/kristal_nobg.png" alt="Kristal" class="photo-img" />
          <Transition name="msg">
            <div v-if="showMsg" class="hover-msg">
              <span class="msg-wave">👋</span>
              <span class="msg-text">¡Bienvenido!<br/>Mi nombre es <strong>Kristal</strong></span>
            </div>
          </Transition>
          <div class="chip chip-vue"><span class="cdot neon"></span>Vue.js</div>
          <div class="chip chip-node"><span class="cdot blue"></span>Node.js</div>
        </div>

        <!-- Card de código -->
        <div class="code-card">
          <div class="win-bar">
            <span class="wd wd-r"></span>
            <span class="wd wd-y"></span>
            <span class="wd wd-g"></span>
            <span class="win-label">kristal.dev</span>
          </div>
          <div class="code-body">
            <div class="cl"><span class="ln">1</span><span class="kw">const</span><span class="id"> dev </span><span class="op">= {</span></div>
            <div class="cl"><span class="ln">2</span><span class="ind"><span class="id">name</span><span class="op">: </span><span class="str">"Kristal"</span><span class="op">,</span></span></div>
            <div class="cl"><span class="ln">3</span><span class="ind"><span class="id">stack</span><span class="op">: [</span><span class="str">"Vue"</span><span class="op">, </span><span class="str">"Node"</span><span class="op">, </span><span class="str">"TS"</span><span class="op">],</span></span></div>
            <div class="cl"><span class="ln">4</span><span class="ind"><span class="fn">available</span><span class="op">: </span><span class="kw">true</span><span class="op">,</span><span class="cursor"></span></span></div>
            <div class="cl"><span class="ln">5</span><span class="op">}</span></div>
          </div>
          <div class="status-bar">
            <div class="status-l"><span class="status-dot"></span>TypeScript · Vue 3</div>
            <div class="status-pills">
              <span class="sp">Vue</span><span class="sp">Node</span><span class="sp">TS</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'

const canvasRef = ref<HTMLCanvasElement | null>(null)
const showMsg   = ref(false)
let animFrameId = 0
let cleanupFn: (() => void) | null = null

function scrollTo(id: string): void {
  const el = document.getElementById(id)
  if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

onMounted(() => {
  const canvas = canvasRef.value
  if (!canvas) return
  const section = canvas.parentElement
  if (!section) return

  let W = section.clientWidth
  let H = section.clientHeight || 620

  const scene  = new THREE.Scene()
  const camera = new THREE.PerspectiveCamera(60, W / H, 0.1, 1000)
  camera.position.z = 6

  const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true })
  renderer.setSize(W, H)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.setClearColor(0x000000, 0)

  const cNeon = new THREE.Color('#00ff9d')
  const cPink = new THREE.Color('#ff2d78')
  const cBlue = new THREE.Color('#4d9fff')
  const cPurp = new THREE.Color('#a855f7')
  const palette = [cNeon, cNeon, cNeon, cBlue, cPink, cPurp]

  const COUNT = 220
  interface Particle { x:number;y:number;z:number;vx:number;vy:number;vz:number;color:THREE.Color }
  const pts: Particle[] = []
  for (let i = 0; i < COUNT; i++) {
    pts.push({
      x:(Math.random()-.5)*18, y:(Math.random()-.5)*10, z:(Math.random()-.5)*5,
      vx:(Math.random()-.5)*0.005, vy:(Math.random()-.5)*0.004, vz:(Math.random()-.5)*0.002,
      color: palette[Math.floor(Math.random()*palette.length)]!.clone(),
    })
  }

  const ptPos = new Float32Array(COUNT*3)
  const ptCol = new Float32Array(COUNT*3)
  const ptGeo = new THREE.BufferGeometry()
  for (let i=0;i<COUNT;i++) {
    const p=pts[i]!
    ptPos[i*3]=p.x; ptPos[i*3+1]=p.y; ptPos[i*3+2]=p.z
    ptCol[i*3]=p.color.r; ptCol[i*3+1]=p.color.g; ptCol[i*3+2]=p.color.b
  }
  ptGeo.setAttribute('position',new THREE.BufferAttribute(ptPos,3))
  ptGeo.setAttribute('color',   new THREE.BufferAttribute(ptCol,3))
  scene.add(new THREE.Points(ptGeo, new THREE.PointsMaterial({size:0.12,vertexColors:true,transparent:true,opacity:1.0,sizeAttenuation:true})))

  const techData = [
    {color:cNeon,pos:[-5.5,2.5,-1],r:0.22},{color:cBlue,pos:[5,-2,-1],r:0.18},
    {color:cPink,pos:[-4,-2.8,0],r:0.20},{color:cPurp,pos:[4.5,2.2,-0.5],r:0.15},
    {color:cNeon,pos:[0,3.8,-1.5],r:0.17},{color:cBlue,pos:[-2,-3.8,0.5],r:0.19},
  ]
  const techMeshes: THREE.Mesh[] = []
  techData.forEach(({color,pos,r}) => {
    const m = new THREE.Mesh(new THREE.IcosahedronGeometry(r,1),new THREE.MeshBasicMaterial({color,wireframe:true,transparent:true,opacity:0.75}))
    m.position.set(pos[0]!,pos[1]!,pos[2]!); scene.add(m); techMeshes.push(m)
  })

  const torus1 = new THREE.Mesh(new THREE.TorusGeometry(2.8,0.02,8,90),new THREE.MeshBasicMaterial({color:cNeon,transparent:true,opacity:0.14}))
  torus1.rotation.x=Math.PI/3; scene.add(torus1)
  const torus2 = new THREE.Mesh(new THREE.TorusGeometry(3.8,0.015,8,90),new THREE.MeshBasicMaterial({color:cPink,transparent:true,opacity:0.09}))
  torus2.rotation.x=-Math.PI/4; torus2.rotation.y=Math.PI/5; scene.add(torus2)

  const MAX_DIST=1.2; const MAX_LINES=COUNT*COUNT
  const linePos=new Float32Array(MAX_LINES*6); const lineCol=new Float32Array(MAX_LINES*6)
  const lineGeo=new THREE.BufferGeometry()
  const lpA=new THREE.BufferAttribute(linePos,3).setUsage(THREE.DynamicDrawUsage)
  const lcA=new THREE.BufferAttribute(lineCol,3).setUsage(THREE.DynamicDrawUsage)
  lineGeo.setAttribute('position',lpA); lineGeo.setAttribute('color',lcA)
  scene.add(new THREE.LineSegments(lineGeo,new THREE.LineBasicMaterial({vertexColors:true,transparent:true,opacity:0.28})))

  let mx=0,my=0,time=0,frame=0
  const onMM=(e:MouseEvent)=>{mx=(e.clientX/window.innerWidth-.5)*.3;my=(e.clientY/window.innerHeight-.5)*.2}
  const onRz=()=>{W=section.clientWidth;H=section.clientHeight||620;camera.aspect=W/H;camera.updateProjectionMatrix();renderer.setSize(W,H)}
  window.addEventListener('mousemove',onMM)
  window.addEventListener('resize',onRz)

  function animate(): void {
    animFrameId=requestAnimationFrame(animate)
    frame++; time+=0.01
    torus1.rotation.z+=0.003; torus2.rotation.z-=0.002
    techMeshes.forEach((m,i)=>{m.rotation.x+=0.008+i*.002;m.rotation.y+=0.006+i*.001;m.position.y+=Math.sin(time+i)*0.003})
    for(let i=0;i<COUNT;i++){
      const p=pts[i]; if(!p) continue
      p.x+=p.vx;p.y+=p.vy;p.z+=p.vz
      if(Math.abs(p.x)>9)p.vx*=-1;if(Math.abs(p.y)>5)p.vy*=-1;if(Math.abs(p.z)>2.5)p.vz*=-1
      ptPos[i*3]=p.x;ptPos[i*3+1]=p.y;ptPos[i*3+2]=p.z
    }
    ptGeo.attributes['position']!.needsUpdate=true
    if(frame%2===0){
      let li=0
      outer:for(let i=0;i<COUNT;i++){for(let j=i+1;j<COUNT;j++){
        const pi=pts[i],pj=pts[j]; if(!pi||!pj)continue
        const dx=pi.x-pj.x,dy=pi.y-pj.y,dz=pi.z-pj.z
        const dist=Math.sqrt(dx*dx+dy*dy+dz*dz)
        if(dist<MAX_DIST){
          const a=(1-dist/MAX_DIST)*0.9
          linePos[li*6]=pi.x;linePos[li*6+1]=pi.y;linePos[li*6+2]=pi.z
          linePos[li*6+3]=pj.x;linePos[li*6+4]=pj.y;linePos[li*6+5]=pj.z
          lineCol[li*6]=pi.color.r*a;lineCol[li*6+1]=pi.color.g*a;lineCol[li*6+2]=pi.color.b*a
          lineCol[li*6+3]=pj.color.r*a;lineCol[li*6+4]=pj.color.g*a;lineCol[li*6+5]=pj.color.b*a
          li++;if(li>=MAX_LINES)break outer
        }
      }}
      lineGeo.setDrawRange(0,li*2);lpA.needsUpdate=true;lcA.needsUpdate=true
    }
    scene.rotation.y+=(mx-scene.rotation.y)*.025
    scene.rotation.x+=(my-scene.rotation.x)*.025
    renderer.render(scene,camera)
  }
  animate()
  cleanupFn=()=>{cancelAnimationFrame(animFrameId);renderer.dispose();window.removeEventListener('mousemove',onMM);window.removeEventListener('resize',onRz)}
})

onUnmounted(()=>{ if(cleanupFn) cleanupFn() })
</script>

<style scoped>
.hero{position:relative;overflow:hidden;padding:60px 40px 60px;border-bottom:1px solid var(--brd);min-height:620px}
.hero-canvas{position:absolute;inset:0;width:100%!important;height:100%!important;pointer-events:none;z-index:0}
.hero-overlay{position:absolute;inset:0;background:radial-gradient(ellipse 70% 80% at 50% 50%,rgba(4,4,13,.2) 0%,rgba(4,4,13,.68) 100%);z-index:1;pointer-events:none}
.hero-inner{position:relative;z-index:2;max-width:1200px;margin:0 auto;display:grid;grid-template-columns:1fr 300px;gap:40px;align-items:center}

.eyebrow{display:inline-flex;align-items:center;gap:9px;padding:6px 14px;border-radius:100px;border:1px solid rgba(0,255,157,.22);background:rgba(4,4,13,.6);margin-bottom:24px;width:fit-content;backdrop-filter:blur(8px)}
.edot{width:6px;height:6px;border-radius:50%;background:var(--neon);box-shadow:0 0 8px var(--neon);animation:pulse-e 2.5s ease-in-out infinite;flex-shrink:0}
@keyframes pulse-e{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.2;transform:scale(.7)}}
.etxt{font-family:var(--font-mono);font-size:11px;color:var(--neon);letter-spacing:.1em}

h1{display:flex;flex-direction:column;gap:2px;margin-bottom:16px}
.h-line1{font-family:var(--font-display);font-size:clamp(28px,4.5vw,52px);font-weight:800;line-height:1.05;letter-spacing:-.04em;color:#fff}
.h-line2{font-family:var(--font-display);font-size:clamp(28px,4.5vw,52px);font-weight:800;line-height:1.05;letter-spacing:-.04em;background:linear-gradient(90deg,var(--neon),var(--blue));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;filter:drop-shadow(0 0 16px rgba(0,255,157,.35))}
.hero-desc{font-size:14px;color:rgba(232,232,245,.55);line-height:1.75;max-width:460px;margin-bottom:14px;font-weight:300}
.hero-quote{font-family:var(--font-display);font-size:13px;font-style:italic;color:var(--pink);border-left:2px solid var(--pink);padding-left:12px;margin-bottom:28px;line-height:1.5;text-shadow:0 0 20px rgba(255,45,120,.4)}
.hero-btns{display:flex;align-items:center;gap:12px;margin-bottom:36px;flex-wrap:wrap}
.btn-neon{display:flex;align-items:center;gap:8px;padding:12px 26px;border-radius:8px;border:1px solid var(--neon);background:rgba(0,255,157,.08);color:var(--neon);font-size:13px;font-weight:500;font-family:var(--font-body);cursor:pointer;letter-spacing:.02em;box-shadow:0 0 20px rgba(0,255,157,.15),inset 0 1px 0 rgba(0,255,157,.1);backdrop-filter:blur(4px);transition:all .2s}
.btn-neon svg{transition:transform .2s}
.btn-neon:hover{background:rgba(0,255,157,.14);box-shadow:0 0 30px rgba(0,255,157,.25);transform:translateY(-1px)}
.btn-neon:hover svg{transform:translateX(4px)}
.btn-ghost{display:inline-block;padding:12px 24px;border-radius:8px;border:1px solid rgba(255,255,255,.12);background:rgba(4,4,13,.5);color:rgba(232,232,245,.5);font-size:13px;font-family:var(--font-body);text-decoration:none;backdrop-filter:blur(4px);transition:all .2s}
.btn-ghost:hover{border-color:rgba(255,255,255,.2);color:#e8e8f5}
.hero-stats{display:flex;align-items:center}
.stat{display:flex;flex-direction:column;gap:4px;padding:0 20px}
.stat:first-child{padding-left:0}.stat:last-child{padding-right:0}
.stat-div{width:1px;height:28px;background:rgba(255,255,255,.1);flex-shrink:0}
.stat-n{font-family:var(--font-display);font-size:30px;font-weight:800;line-height:1;letter-spacing:-.03em;color:#fff}
.stat-n sup{font-size:13px;color:var(--neon);vertical-align:super;line-height:0}
.stat-n.stack{font-size:16px;padding-top:5px;color:var(--blue)}
.stat-n.stack em{font-style:normal;color:var(--neon)}
.stat-l{font-family:var(--font-mono);font-size:10px;color:rgba(232,232,245,.22);letter-spacing:.1em;text-transform:uppercase}

/* ── Columna derecha ── */
.hero-right{display:flex;flex-direction:column;gap:16px;align-items:center}

/* Foto */
.photo-wrap{position:relative;width:280px;flex-shrink:0}
.photo-glow{position:absolute;inset:-16px;border-radius:50%;background:radial-gradient(circle,rgba(0,255,157,.10) 0%,rgba(77,159,255,.06) 50%,transparent 70%);filter:blur(16px);animation:gp 3.5s ease-in-out infinite;pointer-events:none}
@keyframes gp{0%,100%{opacity:.6;transform:scale(1)}50%{opacity:1;transform:scale(1.08)}}
.photo-img{width:100%;display:block;margin-top:-40px;filter:drop-shadow(0 16px 40px rgba(0,0,0,.9)) drop-shadow(0 0 30px rgba(0,255,157,.10));animation:float-p 4s ease-in-out infinite;position:relative;z-index:1}
@keyframes float-p{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}

.chip{position:absolute;display:flex;align-items:center;gap:5px;padding:4px 10px;border-radius:100px;font-family:var(--font-mono);font-size:10px;background:rgba(4,4,13,.9);backdrop-filter:blur(8px);white-space:nowrap;z-index:10;animation:fc 3s ease-in-out infinite}
.cdot{width:5px;height:5px;border-radius:50%;flex-shrink:0}
.cdot.neon{background:#00ff9d;box-shadow:0 0 5px #00ff9d}
.cdot.blue{background:#4d9fff;box-shadow:0 0 5px #4d9fff}
.chip-vue {bottom:20px;left:-40px;border:1px solid rgba(0,255,157,.3);color:#00ff9d;animation-delay:0s}
.chip-node{bottom:50px;right:-52px;border:1px solid rgba(77,159,255,.3);color:#4d9fff;animation-delay:-.8s}
@keyframes fc{0%,100%{transform:translateY(0)}50%{transform:translateY(-5px)}}

/* Card código */
.code-card{width:100%;background:rgba(8,8,20,.88);border:1px solid rgba(0,255,157,.18);border-radius:14px;padding:18px;box-shadow:0 0 0 1px rgba(0,255,157,.05),0 16px 60px rgba(0,0,0,.7),inset 0 1px 0 rgba(0,255,157,.08);backdrop-filter:blur(20px);animation:card-in .8s cubic-bezier(.16,1,.3,1) both;animation-delay:.3s;transition:transform .3s,box-shadow .3s,border-color .3s}
.code-card:hover{transform:translateY(-3px) scale(1.01);border-color:rgba(0,255,157,.3);box-shadow:0 0 30px rgba(0,255,157,.08),0 20px 60px rgba(0,0,0,.8)}
@keyframes card-in{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}
.win-bar{display:flex;align-items:center;gap:6px;margin-bottom:12px;padding-bottom:10px;border-bottom:1px solid rgba(255,255,255,.05)}
.wd{width:9px;height:9px;border-radius:50%;flex-shrink:0}
.wd-r{background:#ff5f57;box-shadow:0 0 5px rgba(255,95,87,.7)}
.wd-y{background:#febc2e;box-shadow:0 0 5px rgba(254,188,46,.7)}
.wd-g{background:#28c840;box-shadow:0 0 5px rgba(40,200,64,.7)}
.win-label{font-family:var(--font-mono);font-size:10px;color:rgba(232,232,245,.2);margin-left:auto}
.code-body{font-family:var(--font-mono);font-size:11px;line-height:1.9;display:flex;flex-direction:column}
.cl{display:flex;align-items:baseline}
.ln{min-width:18px;font-size:10px;color:rgba(255,255,255,.1);user-select:none;flex-shrink:0}
.ind{padding-left:12px}
.kw{color:var(--neon)}.str{color:var(--pink)}.fn{color:var(--blue)}.op{color:rgba(232,232,245,.25)}.id{color:rgba(232,232,245,.75)}
.cursor{display:inline-block;width:2px;height:11px;background:var(--neon);margin-left:1px;vertical-align:middle;box-shadow:0 0 6px var(--neon);animation:blink-c 1s step-end infinite}
@keyframes blink-c{0%,100%{opacity:1}50%{opacity:0}}
.status-bar{display:flex;align-items:center;justify-content:space-between;margin-top:10px;padding-top:8px;border-top:1px solid rgba(255,255,255,.05)}
.status-l{display:flex;align-items:center;gap:5px;font-family:var(--font-mono);font-size:9px;color:rgba(232,232,245,.2)}
.status-dot{width:5px;height:5px;border-radius:50%;background:var(--neon);box-shadow:0 0 5px var(--neon)}
.status-pills{display:flex;gap:4px}
.sp{font-family:var(--font-mono);font-size:9px;padding:2px 6px;border-radius:3px;background:rgba(0,255,157,.05);border:1px solid rgba(0,255,157,.12);color:rgba(0,255,157,.5)}

@media(max-width:1023px){.hero-inner{grid-template-columns:1fr}.hero-right{display:none}}

/* ── Hover mensaje ── */
.hover-msg {
  position: absolute;
  top: 40%; left: -220px;
  transform: translateY(-50%);
  background: rgba(4,4,13,0.96);
  border: 1px solid rgba(0,255,157,0.45);
  border-radius: 18px;
  padding: 24px 32px;
  text-align: center;
  backdrop-filter: blur(20px);
  box-shadow: 0 0 50px rgba(0,255,157,0.25), 0 20px 60px rgba(0,0,0,0.8);
  z-index: 20;
  white-space: nowrap;
  pointer-events: none;
}
.msg-wave {
  font-size: 36px;
  display: block;
  margin-bottom: 10px;
  animation: wave-a .5s ease-in-out infinite;
}
.msg-text {
  font-family: var(--font-display);
  font-size: 22px;
  font-weight: 800;
  color: var(--txt);
  line-height: 1.4;
  letter-spacing: -0.02em;
}
.msg-text strong { color: var(--neon); text-shadow: 0 0 20px rgba(0,255,157,0.5); }
.msg-enter-active, .msg-leave-active { transition: opacity .2s, transform .2s; }
.msg-enter-from, .msg-leave-to { opacity: 0; transform: translateY(calc(-50% + 12px)); }
@keyframes wave-a { 0%,100%{transform:rotate(0deg)} 25%{transform:rotate(25deg)} 75%{transform:rotate(-12deg)} }
@media(max-width:640px){.hero{padding:60px 24px}.stat{padding:0 14px}}
</style>


//jkhuihjkkhjkjhkjhhjkhjk


<iframe src="" frameborder="0"></iframe>