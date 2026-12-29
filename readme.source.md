```aura width=860 height=200 inline align=center link="https://servyy.pages.dev/"
<div style={{
  width: '100%', height: '100%',
  background: 'linear-gradient(135deg, #090F1E 0%, #0E1830 50%, #0A1020 100%)',
  display: 'flex', flexDirection: 'column', alignItems: 'center', justifyContent: 'center',
  position: 'relative', overflow: 'hidden', borderRadius: 18,
  border: '1px solid rgba(145,174,234,0.22)', fontFamily: 'Inter'
}}>

  <style>{`
    @keyframes bn-twinkle {
      0%, 100% { opacity: 0.25; }
      50% { opacity: 0.9; }
    }
    @keyframes bn-breathe {
      0%, 100% { opacity: 0.55; }
      50% { opacity: 0.95; }
    }
    #bn-halo { animation: bn-breathe 11s ease-in-out infinite; }
    #bn-glow-l { animation: bn-breathe 14s ease-in-out infinite reverse; }
    #bn-glow-r { animation: bn-breathe 12s ease-in-out infinite; }
    #bn-s1, #bn-s4, #bn-s7 { animation: bn-twinkle 5s ease-in-out infinite; }
    #bn-s2, #bn-s5, #bn-s8 { animation: bn-twinkle 7.5s ease-in-out infinite reverse; }
    #bn-s3, #bn-s6 { animation: bn-twinkle 6.5s ease-in-out infinite; }
    #bn-orn { animation: bn-breathe 7s ease-in-out infinite; }
  `}</style>

  <svg width="860" height="200" viewBox="0 0 860 200" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="bn-g-halo" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(145,174,234,0.30)" />
        <stop offset="48%" stopColor="rgba(150,135,215,0.11)" />
        <stop offset="100%" stopColor="rgba(150,135,215,0)" />
      </radialGradient>
      <radialGradient id="bn-g-left" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(70,110,200,0.34)" />
        <stop offset="100%" stopColor="rgba(70,110,200,0)" />
      </radialGradient>
      <radialGradient id="bn-g-right" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(150,120,220,0.26)" />
        <stop offset="100%" stopColor="rgba(150,120,220,0)" />
      </radialGradient>
    </defs>

    <ellipse id="bn-glow-l" cx="70" cy="175" rx="250" ry="150" fill="url(#bn-g-left)" />
    <ellipse id="bn-glow-r" cx="800" cy="35" rx="220" ry="140" fill="url(#bn-g-right)" />
    <ellipse id="bn-halo" cx="430" cy="108" rx="340" ry="92" fill="url(#bn-g-halo)" />

    <circle id="bn-s1" cx="118" cy="42" r="1.2" fill="#AFC2E8" />
    <circle id="bn-s2" cx="196" cy="150" r="1" fill="#A99ADB" />
    <circle id="bn-s3" cx="262" cy="64" r="1.1" fill="#DCE7FF" />
    <circle id="bn-s4" cx="318" cy="140" r="0.9" fill="#AFC2E8" />
    <circle id="bn-s5" cx="588" cy="52" r="1" fill="#DCE7FF" />
    <circle id="bn-s6" cx="668" cy="132" r="1.2" fill="#AFC2E8" />
    <circle id="bn-s7" cx="742" cy="72" r="0.9" fill="#A99ADB" />
    <circle id="bn-s8" cx="650" cy="34" r="0.9" fill="#DCE7FF" />
    <circle cx="156" cy="104" r="0.8" fill="#91AEEA" opacity="0.7" />
    <circle cx="712" cy="166" r="0.8" fill="#91AEEA" opacity="0.7" />
    <circle cx="96" cy="148" r="0.9" fill="#AFC2E8" opacity="0.7" />
    <circle cx="774" cy="116" r="0.8" fill="#A99ADB" opacity="0.7" />

    <g id="bn-orn">
      <path d="M 430 34 L 432.2 39.8 L 438 42 L 432.2 44.2 L 430 50 L 427.8 44.2 L 422 42 L 427.8 39.8 Z" fill="#DCE7FF" opacity="0.9" />
      <circle cx="408" cy="42" r="1.4" fill="#AFC2E8" opacity="0.8" />
      <circle cx="452" cy="42" r="1.4" fill="#AFC2E8" opacity="0.8" />
      <circle cx="390" cy="42" r="0.8" fill="#A99ADB" opacity="0.6" />
      <circle cx="470" cy="42" r="0.8" fill="#A99ADB" opacity="0.6" />
    </g>
  </svg>

  <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', gap: 12, position: 'relative' }}>
    <div style={{ display: 'flex', fontSize: 56, fontWeight: 800, color: '#F4F7FF', letterSpacing: '-0.5px', lineHeight: 1 }}>
      { 'vanilla' }
    </div>
    <div style={{ display: 'flex', fontSize: 13.5, color: 'rgba(188,201,232,0.86)', fontWeight: 400, letterSpacing: '1.5px' }}>
      {'servyy / servfur · digital creations & little experiments'}
    </div>
  </div>
</div>
```

<p align="center">
  ╭・ ─────────── ♡ ─────────── ・╮<br/>
  <strong>♡ technologies ♡</strong>
</p>

<p align="center">
  <img alt="C++" height="28" src="https://img.shields.io/badge/C%2B%2B-8FAEE8?style=for-the-badge&logo=cplusplus&logoColor=0B1224" />&nbsp;
  <img alt="C#" height="28" src="https://img.shields.io/badge/C%23-A99ADB?style=for-the-badge&logo=dotnet&logoColor=0B1224" />&nbsp;
  <img alt="HTML" height="28" src="https://img.shields.io/badge/HTML-C9D5EE?style=for-the-badge&logo=html5&logoColor=0B1224" />&nbsp;
  <img alt="JavaScript" height="28" src="https://img.shields.io/badge/JavaScript-B7C4E2?style=for-the-badge&logo=javascript&logoColor=0B1224" />&nbsp;
  <img alt="CSS" height="28" src="https://img.shields.io/badge/CSS-7E9BD4?style=for-the-badge&logo=css&logoColor=0B1224" />&nbsp;
  <img alt="Python" height="28" src="https://img.shields.io/badge/Python-BFB2E2?style=for-the-badge&logo=python&logoColor=0B1224" />
</p>

<p align="center">
  <img alt="GitHub Actions" height="28" src="https://img.shields.io/badge/GitHub%20Actions-22314F?style=for-the-badge&logo=githubactions&logoColor=DCE7FF" />&nbsp;
  <img alt="Markdown" height="28" src="https://img.shields.io/badge/Markdown-22314F?style=for-the-badge&logo=markdown&logoColor=DCE7FF" />&nbsp;
  <img alt="SVG" height="28" src="https://img.shields.io/badge/SVG-22314F?style=for-the-badge&logo=svg&logoColor=DCE7FF" />
</p>

<p align="center">
  ╰・ ─────────── ♡ ─────────── ・╯
</p>

<br/>

<p align="center">
  ╭・ ─────────── ୨୧ ─────────── ・╮<br/>
  <strong>୨୧ github activity ୨୧</strong>
</p>

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=heliynn&bg_color=0B1224&title_color=DCE7FF&text_color=AFC2E8&icon_color=91AEEA&border_color=344B70&hide_border=false" height="165" alt="heliynn github stats" />
</p>

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=heliynn&layout=compact&bg_color=0B1224&title_color=DCE7FF&text_color=AFC2E8&border_color=344B70&hide_border=false" height="165" alt="heliynn top languages" />
</p>

<p align="center">
  ╰・ ─────────── ୨୧ ─────────── ・╯
</p>
