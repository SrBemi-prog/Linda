<template>
  <section id="hero" class="hero">
    <canvas ref="canvasRef" class="hero-canvas" aria-hidden="true"></canvas>
    <div class="hero-overlay" aria-hidden="true"></div>

    <div class="hero-inner">
      <!-- ── Columna izquierda ── -->
      <div class="hero-left">
        <div class="eyebrow">
          <span class="edot"></span>
          <span class="etxt">Disponible para nuevos proyectos — Santiago, Chile</span>
        </div>

        <h1>
          Fullstack Developer<span class="h-dot">.</span>
        </h1>
        <p class="hero-lede">
          Construyo productos digitales <strong>escalables</strong>,
          con foco en rendimiento, experiencia de usuario y arquitectura limpia.
        </p>
        <p class="hero-desc">
          Trabajo con <strong>Vue 3, TypeScript y Node.js</strong> para empresas y clientes
          que necesitan aplicaciones web reales: APIs, dashboards, e-commerce e interfaces
          orientadas a conversión.
        </p>

        <div class="hero-btns">
          <button class="btn-primary" @click="scrollTo('proyectos')">
            <span>Ver proyectos</span>
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
              <path d="M5 12h14M12 5l7 7-7 7"/>
            </svg>
          </button>
          <button class="btn-ghost" @click="scrollTo('contacto')">
            Contactarme
          </button>
          <a href="/cv.pdf" download class="btn-link">
            Descargar CV
            <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4M7 10l5 5 5-5M12 15V3"/>
            </svg>
          </a>
        </div>

        <div class="hero-stats">
          <div class="stat">
            <span class="stat-n">+2<em>años</em></span>
            <span class="stat-l">construyendo productos digitales</span>
          </div>
          <div class="stat-div"></div>
          <div class="stat">
            <span class="stat-n">+10<em>proyectos</em></span>
            <span class="stat-l">web apps, APIs y landings</span>
          </div>
          <div class="stat-div"></div>
          <div class="stat">
            <span class="stat-n stack">Vue · Node · TS</span>
            <span class="stat-l">stack principal</span>
          </div>
        </div>
      </div>

      <!-- ── Columna derecha: foto + card ── -->
      <div class="hero-right">

        <!-- Foto flotante -->
        <div class="photo-wrap" @mouseenter="showMsg = true" @mouseleave="showMsg = false">
          <div class="photo-ring" aria-hidden="true"></div>
          <div class="photo-glow" aria-hidden="true"></div>
          <img src="/kristal_nobg.png" alt="Kristal Fincheira" class="photo-img" />
          <Transition name="msg">
            <div v-if="showMsg" class="hover-msg">
              <span class="msg-wave">👋</span>
              <span class="msg-text">Hola, soy <strong>Kristal<em>.</em></strong></span>
            </div>
          </Transition>
          <div class="chip chip-vue"><span class="cdot neon"></span>Vue 3</div>
          <div class="chip chip-node"><span class="cdot blue"></span>Node.js</div>
        </div>

        <!-- Card de código -->
        <div class="code-card">
          <div class="win-bar">
            <span class="wd wd-r"></span>
            <span class="wd wd-y"></span>
            <span class="wd wd-g"></span>
            <span class="win-label">profile.ts</span>
          </div>
          <div class="code-body">
            <div class="cl"><span class="ln">1</span><span class="kw">const</span><span class="id"> dev </span><span class="op">= {</span></div>
            <div class="cl"><span class="ln">2</span><span class="ind"><span class="id">name</span><span class="op">: </span><span class="str">"Kristal Fincheira"</span><span class="op">,</span></span></div>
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
  let H = section.clientHeight || 720

  const scene  = new THREE.Scene()
  const camera = new THREE.PerspectiveCamera(60, W / H, 0.1, 1000)
  camera.position.z = 6

  const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true })
  renderer.setSize(W, H)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.setClearColor(0x000000, 0)

  // Paleta suavizada — colores menos saturados para evitar sensación "llamativa".
  const cNeon = new THREE.Color('#4ade9b')
  const cBlue = new THREE.Color('#7aa7e8')
  const cPink = new THREE.Color('#b88aa8')
  const palette = [cNeon, cNeon, cNeon, cNeon, cBlue, cBlue, cPink]

  const COUNT = 140
  interface Particle { x:number;y:number;z:number;vx:number;vy:number;vz:number;color:THREE.Color }
  const pts: Particle[] = []
  for (let i = 0; i < COUNT; i++) {
    pts.push({
      x:(Math.random()-.5)*18, y:(Math.random()-.5)*10, z:(Math.random()-.5)*5,
      vx:(Math.random()-.5)*0.004, vy:(Math.random()-.5)*0.003, vz:(Math.random()-.5)*0.0015,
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
  scene.add(new THREE.Points(ptGeo, new THREE.PointsMaterial({
    size: 0.09,
    vertexColors: true,
    transparent: true,
    opacity: 0.55,
    sizeAttenuation: true,
  })))

  const techData = [
    {color:cNeon,pos:[-5.5,2.5,-1],r:0.18},{color:cBlue,pos:[5,-2,-1],r:0.15},
    {color:cPink,pos:[-4,-2.8,0],r:0.16},{color:cBlue,pos:[4.5,2.2,-0.5],r:0.13},
    {color:cNeon,pos:[0,3.8,-1.5],r:0.14},{color:cBlue,pos:[-2,-3.8,0.5],r:0.16},
  ]
  const techMeshes: THREE.Mesh[] = []
  techData.forEach(({color,pos,r}) => {
    const m = new THREE.Mesh(
      new THREE.IcosahedronGeometry(r,1),
      new THREE.MeshBasicMaterial({ color, wireframe:true, transparent:true, opacity: 0.30 })
    )
    m.position.set(pos[0]!,pos[1]!,pos[2]!); scene.add(m); techMeshes.push(m)
  })

  const torus1 = new THREE.Mesh(
    new THREE.TorusGeometry(2.8,0.015,8,90),
    new THREE.MeshBasicMaterial({ color:cNeon, transparent:true, opacity:0.07 })
  )
  torus1.rotation.x=Math.PI/3; scene.add(torus1)
  const torus2 = new THREE.Mesh(
    new THREE.TorusGeometry(3.8,0.012,8,90),
    new THREE.MeshBasicMaterial({ color:cBlue, transparent:true, opacity:0.05 })
  )
  torus2.rotation.x=-Math.PI/4; torus2.rotation.y=Math.PI/5; scene.add(torus2)

  const MAX_DIST=1.1; const MAX_LINES=COUNT*COUNT
  const linePos=new Float32Array(MAX_LINES*6); const lineCol=new Float32Array(MAX_LINES*6)
  const lineGeo=new THREE.BufferGeometry()
  const lpA=new THREE.BufferAttribute(linePos,3).setUsage(THREE.DynamicDrawUsage)
  const lcA=new THREE.BufferAttribute(lineCol,3).setUsage(THREE.DynamicDrawUsage)
  lineGeo.setAttribute('position',lpA); lineGeo.setAttribute('color',lcA)
  scene.add(new THREE.LineSegments(lineGeo, new THREE.LineBasicMaterial({
    vertexColors: true, transparent: true, opacity: 0.12,
  })))

  let mx=0,my=0,time=0,frame=0
  const onMM=(e:MouseEvent)=>{mx=(e.clientX/window.innerWidth-.5)*.22;my=(e.clientY/window.innerHeight-.5)*.14}
  const onRz=()=>{W=section.clientWidth;H=section.clientHeight||720;camera.aspect=W/H;camera.updateProjectionMatrix();renderer.setSize(W,H)}
  window.addEventListener('mousemove',onMM)
  window.addEventListener('resize',onRz)

  function animate(): void {
    animFrameId=requestAnimationFrame(animate)
    frame++; time+=0.01
    torus1.rotation.z+=0.002; torus2.rotation.z-=0.0015
    techMeshes.forEach((m,i)=>{m.rotation.x+=0.006+i*.0015;m.rotation.y+=0.004+i*.001;m.position.y+=Math.sin(time+i)*0.0025})
    for(let i=0;i<COUNT;i++){
      const p=pts[i]; if(!p) continue
      p.x+=p.vx;p.y+=p.vy;p.z+=p.vz
      if(Math.abs(p.x)>9)p.vx*=-1;if(Math.abs(p.y)>5)p.vy*=-1;if(Math.abs(p.z)>2.5)p.vz*=-1
      ptPos[i*3]=p.x;ptPos[i*3+1]=p.y;ptPos[i*3+2]=p.z
    }
    ptGeo.attributes['position']!.needsUpdate=true
    if(frame%3===0){
      let li=0
      outer:for(let i=0;i<COUNT;i++){for(let j=i+1;j<COUNT;j++){
        const pi=pts[i],pj=pts[j]; if(!pi||!pj)continue
        const dx=pi.x-pj.x,dy=pi.y-pj.y,dz=pi.z-pj.z
        const dist=Math.sqrt(dx*dx+dy*dy+dz*dz)
        if(dist<MAX_DIST){
          const a=(1-dist/MAX_DIST)*0.5
          linePos[li*6]=pi.x;linePos[li*6+1]=pi.y;linePos[li*6+2]=pi.z
          linePos[li*6+3]=pj.x;linePos[li*6+4]=pj.y;linePos[li*6+5]=pj.z
          lineCol[li*6]=pi.color.r*a;lineCol[li*6+1]=pi.color.g*a;lineCol[li*6+2]=pi.color.b*a
          lineCol[li*6+3]=pj.color.r*a;lineCol[li*6+4]=pj.color.g*a;lineCol[li*6+5]=pj.color.b*a
          li++;if(li>=MAX_LINES)break outer
        }
      }}
      lineGeo.setDrawRange(0,li*2);lpA.needsUpdate=true;lcA.needsUpdate=true
    }
    scene.rotation.y+=(mx-scene.rotation.y)*.02
    scene.rotation.x+=(my-scene.rotation.x)*.02
    renderer.render(scene,camera)
  }
  animate()
  cleanupFn=()=>{cancelAnimationFrame(animFrameId);renderer.dispose();window.removeEventListener('mousemove',onMM);window.removeEventListener('resize',onRz)}
})

onUnmounted(()=>{ if(cleanupFn) cleanupFn() })
</script>

<style scoped>
.hero {
  position: relative;
  overflow: hidden;
  padding: 120px 40px 110px;
  min-height: 720px;
  border-bottom: 1px solid var(--brd);
}

.hero-canvas {
  position: absolute; inset: 0;
  width: 100% !important; height: 100% !important;
  pointer-events: none; z-index: 0;
  opacity: 0.75;
}

.hero-overlay {
  position: absolute; inset: 0;
  background:
    radial-gradient(ellipse 70% 80% at 50% 50%, rgba(5,6,13,0) 0%, rgba(5,6,13,0.55) 65%, rgba(5,6,13,0.85) 100%),
    linear-gradient(180deg, rgba(5,6,13,0.2) 0%, rgba(5,6,13,0) 20%, rgba(5,6,13,0) 80%, rgba(5,6,13,0.4) 100%);
  z-index: 1; pointer-events: none;
}

.hero-inner {
  position: relative; z-index: 2;
  max-width: 1200px; margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 320px;
  gap: 64px;
  align-items: center;
}

/* ── Eyebrow ── */
.eyebrow {
  display: inline-flex; align-items: center; gap: 10px;
  padding: 7px 16px;
  border-radius: 100px;
  border: 1px solid rgba(74, 222, 155, 0.25);
  background: rgba(5, 6, 13, 0.55);
  margin-bottom: 28px;
  width: fit-content;
  backdrop-filter: blur(10px);
}
.edot {
  width: 6px; height: 6px; border-radius: 50%;
  background: var(--neon); box-shadow: 0 0 8px rgba(74, 222, 155, 0.7);
  animation: pulse-e 2.5s ease-in-out infinite;
  flex-shrink: 0;
}
@keyframes pulse-e { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:.3;transform:scale(.7)} }
.etxt {
  font-family: var(--font-body);
  font-size: 12px;
  font-weight: 500;
  color: var(--neon-soft);
  letter-spacing: 0.02em;
}

/* ── Headline ── */
h1 {
  font-family: var(--font-display);
  font-size: clamp(44px, 6.5vw, 82px);
  font-weight: 700;
  line-height: 1;
  letter-spacing: -0.045em;
  color: var(--txt);
  margin-bottom: 24px;
}
.h-dot {
  color: var(--neon);
  text-shadow: 0 0 24px rgba(74, 222, 155, 0.5);
}

.hero-lede {
  font-family: var(--font-body);
  font-size: clamp(16px, 1.4vw, 19px);
  font-weight: 400;
  color: var(--txt-soft);
  line-height: 1.55;
  max-width: 560px;
  margin-bottom: 18px;
  letter-spacing: -0.005em;
}
.hero-lede strong { color: var(--txt); font-weight: 600; }

.hero-desc {
  font-size: 14.5px;
  color: var(--sub);
  line-height: 1.7;
  max-width: 540px;
  margin-bottom: 36px;
  font-weight: 400;
}
.hero-desc strong { color: var(--txt-soft); font-weight: 500; }

/* ── Buttons ── */
.hero-btns {
  display: flex; align-items: center;
  gap: 14px;
  margin-bottom: 48px;
  flex-wrap: wrap;
}

.btn-primary {
  display: inline-flex; align-items: center; gap: 9px;
  padding: 13px 24px;
  border-radius: 10px;
  border: 1px solid rgba(74, 222, 155, 0.5);
  background: linear-gradient(180deg, rgba(74, 222, 155, 0.14), rgba(74, 222, 155, 0.08));
  color: var(--neon-soft);
  font-family: var(--font-body);
  font-size: 14px;
  font-weight: 500;
  letter-spacing: 0.005em;
  cursor: pointer;
  box-shadow: 0 0 0 0 rgba(74, 222, 155, 0), 0 6px 20px rgba(74, 222, 155, 0.08), inset 0 1px 0 rgba(255,255,255, 0.06);
  transition: transform .25s var(--ease-out), box-shadow .25s var(--ease-out), background .25s var(--ease-out);
}
.btn-primary svg { transition: transform .25s var(--ease-out); }
.btn-primary:hover {
  transform: translateY(-2px);
  background: linear-gradient(180deg, rgba(74, 222, 155, 0.22), rgba(74, 222, 155, 0.12));
  box-shadow: 0 0 0 3px rgba(74, 222, 155, 0.08), 0 12px 28px rgba(74, 222, 155, 0.18), inset 0 1px 0 rgba(255,255,255, 0.08);
}
.btn-primary:hover svg { transform: translateX(4px); }

.btn-ghost {
  display: inline-flex; align-items: center;
  padding: 13px 22px;
  border-radius: 10px;
  border: 1px solid var(--brd2);
  background: rgba(255,255,255,0.02);
  color: var(--txt-soft);
  font-family: var(--font-body);
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: transform .25s var(--ease-out), border-color .25s var(--ease-out), color .25s var(--ease-out), background .25s var(--ease-out);
}
.btn-ghost:hover {
  transform: translateY(-2px);
  border-color: rgba(255,255,255, 0.22);
  color: var(--txt);
  background: rgba(255,255,255, 0.04);
}

.btn-link {
  display: inline-flex; align-items: center; gap: 6px;
  margin-left: 4px;
  padding: 6px 4px;
  color: var(--sub);
  text-decoration: none;
  font-size: 13px;
  font-weight: 500;
  border-bottom: 1px solid transparent;
  transition: color .2s, border-color .2s;
}
.btn-link:hover { color: var(--neon-soft); border-bottom-color: rgba(74, 222, 155, 0.4); }

/* ── Stats ── */
.hero-stats {
  display: flex; align-items: stretch;
  gap: 0;
}
.stat {
  display: flex; flex-direction: column; gap: 6px;
  padding: 0 24px;
}
.stat:first-child { padding-left: 0; }
.stat:last-child { padding-right: 0; }
.stat-div { width: 1px; background: var(--brd2); flex-shrink: 0; }
.stat-n {
  display: inline-flex;
  align-items: baseline;
  gap: 8px;
  font-family: var(--font-display);
  font-size: 32px;
  font-weight: 600;
  line-height: 1;
  letter-spacing: -0.035em;
  color: var(--txt);
}
.stat-n em {
  font-family: var(--font-body);
  font-style: normal;
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--neon-soft);
}
.stat-n.stack {
  font-family: var(--font-body);
  font-size: 14.5px;
  font-weight: 600;
  letter-spacing: 0.01em;
  color: var(--txt);
  padding-top: 8px;
}
.stat-l {
  font-family: var(--font-body);
  font-size: 11.5px;
  font-weight: 400;
  color: var(--dim);
  letter-spacing: 0.02em;
  line-height: 1.45;
  max-width: 180px;
}

/* ── Columna derecha ── */
.hero-right { display: flex; flex-direction: column; gap: 20px; align-items: center; }

/* Photo + ring/glow */
.photo-wrap { position: relative; width: 300px; flex-shrink: 0; }
.photo-ring {
  position: absolute;
  inset: -6px;
  border-radius: 50%;
  border: 1px solid rgba(74, 222, 155, 0.22);
  box-shadow:
    inset 0 0 40px rgba(74, 222, 155, 0.08),
    0 0 0 1px rgba(255, 255, 255, 0.02);
  pointer-events: none;
  animation: ring-rot 18s linear infinite;
}
.photo-ring::before {
  content: '';
  position: absolute; inset: -1px;
  border-radius: 50%;
  background: conic-gradient(
    from 210deg,
    rgba(74, 222, 155, 0) 0%,
    rgba(74, 222, 155, 0.5) 15%,
    rgba(122, 167, 232, 0.35) 30%,
    rgba(74, 222, 155, 0) 50%,
    rgba(74, 222, 155, 0) 100%
  );
  mask: radial-gradient(farthest-side, transparent calc(100% - 1px), #000 calc(100% - 1px));
  -webkit-mask: radial-gradient(farthest-side, transparent calc(100% - 1px), #000 calc(100% - 1px));
  opacity: 0.7;
}
@keyframes ring-rot { to { transform: rotate(360deg); } }

.photo-glow {
  position: absolute; inset: -24px;
  border-radius: 50%;
  background:
    radial-gradient(circle at 50% 50%, rgba(74, 222, 155, 0.16) 0%, rgba(122, 167, 232, 0.08) 40%, transparent 70%);
  filter: blur(22px);
  animation: gp 5s ease-in-out infinite;
  pointer-events: none;
  z-index: 0;
}
@keyframes gp { 0%,100%{opacity:.55;transform:scale(1)} 50%{opacity:.85;transform:scale(1.05)} }

.photo-img {
  width: 100%;
  display: block;
  margin-top: -30px;
  position: relative;
  z-index: 1;
  filter:
    drop-shadow(0 18px 40px rgba(0,0,0,0.75))
    drop-shadow(0 0 24px rgba(74, 222, 155, 0.14))
    drop-shadow(0 0 40px rgba(122, 167, 232, 0.08));
  animation: float-p 5s ease-in-out infinite;
}
@keyframes float-p { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-8px)} }

.chip {
  position: absolute;
  display: flex; align-items: center; gap: 6px;
  padding: 5px 11px;
  border-radius: 100px;
  font-family: var(--font-body);
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.01em;
  background: rgba(5, 6, 13, 0.85);
  backdrop-filter: blur(10px);
  white-space: nowrap;
  z-index: 10;
  animation: fc 4s ease-in-out infinite;
}
.cdot { width: 5px; height: 5px; border-radius: 50%; flex-shrink: 0; }
.cdot.neon { background: var(--neon); box-shadow: 0 0 5px rgba(74, 222, 155, 0.8); }
.cdot.blue { background: var(--blue); box-shadow: 0 0 5px rgba(122, 167, 232, 0.8); }
.chip-vue  { bottom: 40px;  left: -44px; border: 1px solid rgba(74, 222, 155, 0.3);  color: var(--neon-soft); animation-delay: 0s; }
.chip-node { bottom: 72px; right: -54px; border: 1px solid rgba(122, 167, 232, 0.3); color: var(--blue); animation-delay: -.8s; }
@keyframes fc { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-5px)} }

/* Code card */
.code-card {
  width: 100%;
  background: rgba(10, 11, 20, 0.88);
  border: 1px solid rgba(74, 222, 155, 0.14);
  border-radius: 14px;
  padding: 18px;
  box-shadow:
    0 0 0 1px rgba(74, 222, 155, 0.04),
    0 20px 60px rgba(0, 0, 0, 0.6),
    inset 0 1px 0 rgba(255, 255, 255, 0.04);
  backdrop-filter: blur(20px);
  animation: card-in .8s var(--ease-out) both;
  animation-delay: .3s;
  transition: transform .3s var(--ease-out), box-shadow .3s var(--ease-out), border-color .3s var(--ease-out);
}
.code-card:hover {
  transform: translateY(-3px);
  border-color: rgba(74, 222, 155, 0.28);
  box-shadow:
    0 0 0 1px rgba(74, 222, 155, 0.08),
    0 24px 60px rgba(0, 0, 0, 0.7),
    inset 0 1px 0 rgba(255, 255, 255, 0.05);
}
@keyframes card-in { from { opacity: 0; transform: translateY(16px); } to { opacity: 1; transform: translateY(0); } }

.win-bar {
  display: flex; align-items: center; gap: 6px;
  margin-bottom: 12px; padding-bottom: 10px;
  border-bottom: 1px solid rgba(255,255,255,0.05);
}
.wd { width: 9px; height: 9px; border-radius: 50%; flex-shrink: 0; }
.wd-r { background: #ff5f57; }
.wd-y { background: #febc2e; }
.wd-g { background: #28c840; }
.win-label {
  font-family: var(--font-mono);
  font-size: 11px;
  color: var(--dim);
  margin-left: auto;
}

.code-body {
  font-family: var(--font-mono);
  font-size: 11.5px;
  line-height: 1.9;
  display: flex; flex-direction: column;
}
.cl { display: flex; align-items: baseline; }
.ln { min-width: 18px; font-size: 10px; color: rgba(255,255,255,0.12); user-select: none; flex-shrink: 0; }
.ind { padding-left: 12px; }
.kw { color: var(--neon); }
.str { color: var(--pink); }
.fn { color: var(--blue); }
.op { color: rgba(232,234,242,0.3); }
.id { color: rgba(232,234,242,0.78); }
.cursor {
  display: inline-block;
  width: 2px; height: 11px;
  background: var(--neon);
  margin-left: 1px;
  vertical-align: middle;
  box-shadow: 0 0 6px rgba(74,222,155,0.7);
  animation: blink-c 1s step-end infinite;
}
@keyframes blink-c { 0%,100%{opacity:1} 50%{opacity:0} }

.status-bar {
  display: flex; align-items: center; justify-content: space-between;
  margin-top: 10px; padding-top: 8px;
  border-top: 1px solid rgba(255,255,255,0.05);
}
.status-l {
  display: flex; align-items: center; gap: 6px;
  font-family: var(--font-body);
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.04em;
  color: var(--dim);
}
.status-dot { width: 5px; height: 5px; border-radius: 50%; background: var(--neon); box-shadow: 0 0 5px rgba(74,222,155,0.7); }
.status-pills { display: flex; gap: 4px; }
.sp {
  font-family: var(--font-body);
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.04em;
  padding: 2px 7px;
  border-radius: 4px;
  background: rgba(74, 222, 155, 0.06);
  border: 1px solid rgba(74, 222, 155, 0.14);
  color: rgba(74, 222, 155, 0.65);
}

/* ── Hover mensaje ── */
.hover-msg {
  position: absolute;
  top: 38%; left: -230px;
  transform: translateY(-50%);
  background: rgba(5, 6, 13, 0.94);
  border: 1px solid rgba(74, 222, 155, 0.35);
  border-radius: 16px;
  padding: 20px 26px;
  text-align: center;
  backdrop-filter: blur(16px);
  box-shadow: 0 0 40px rgba(74, 222, 155, 0.2), 0 16px 40px rgba(0, 0, 0, 0.6);
  z-index: 20;
  white-space: nowrap;
  pointer-events: none;
}
.msg-wave { font-size: 30px; display: block; margin-bottom: 8px; animation: wave-a .5s ease-in-out infinite; }
.msg-text {
  font-family: var(--font-display);
  font-size: 20px;
  font-weight: 600;
  color: var(--txt);
  line-height: 1.4;
  letter-spacing: -0.015em;
}
.msg-text strong { color: var(--txt); font-weight: 700; }
.msg-text em { color: var(--neon); font-style: normal; }
.msg-enter-active, .msg-leave-active { transition: opacity .2s, transform .2s; }
.msg-enter-from, .msg-leave-to { opacity: 0; transform: translateY(calc(-50% + 10px)); }
@keyframes wave-a { 0%,100%{transform:rotate(0deg)} 25%{transform:rotate(22deg)} 75%{transform:rotate(-10deg)} }

@media (max-width: 1023px) {
  .hero-inner { grid-template-columns: 1fr; gap: 40px; }
  .hero-right { display: none; }
  .hero { padding: 96px 40px 80px; }
}
@media (max-width: 640px) {
  .hero { padding: 72px 24px 60px; }
  .stat { padding: 0 16px; }
  .hero-btns { gap: 10px; }
  .btn-primary, .btn-ghost { padding: 12px 20px; font-size: 13px; }
}
</style>
