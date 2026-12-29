
```aura width=860 height=200 link="https://collectioneur.github.io/readme-aura/"
<div style={{
  width: '100%', height: '100%', background: '#0b1224',
  display: 'flex', alignItems: 'center', fontFamily: 'Inter',
  position: 'relative', overflow: 'hidden', borderRadius: 16,
  border: '1px solid rgba(145,174,234,0.22)'
}}>

  <style>{`
      @keyframes float-slow {
        0%, 100% { transform: translateX(0px); opacity: 0.8; }
        50% { transform: translateX(350px); opacity: 1.2; }
      }
      @keyframes float-medium {
        0%, 100% { transform: translateX(0px); opacity: 0.7; }
        50% { transform: translateX(-250px); opacity: 1.1; }
      }
      @keyframes float-fast {
        0%, 100% { transform: translateX(0px); opacity: 0.9; }
        50% { transform: translateX(200px); opacity: 0.6; }
      }
      @keyframes float-diagonal {
        0%, 100% { transform: translateX(0px); opacity: 0.75; }
        50% { transform: translateX(300px); opacity: 1.0; }
      }
      @keyframes float-wave {
        0%, 100% { transform: translateX(0px); opacity: 0.65; }
        33% { transform: translateX(-160px); opacity: 0.9; }
        66% { transform: translateX(80px); opacity: 1.0; }
      }
      @keyframes float-pulse {
        0%, 100% { transform: scale(1); opacity: 0.8; }
        50% { transform: scale(1.3); opacity: 0.4; }
      }
      #glow-1 { animation: float-slow 8s ease-in-out infinite; }
      #glow-2 { animation: float-medium 12s ease-in-out infinite; }
      #glow-3 { animation: float-fast 9s ease-in-out infinite; }
      #glow-4 { animation: float-slow 11s ease-in-out infinite reverse; }
      #glow-5 { animation: float-medium 14s ease-in-out infinite reverse; }
      #glow-6 { animation: float-diagonal 10s ease-in-out infinite; }
      #glow-7 { animation: float-wave 13s ease-in-out infinite; }
      #glow-8 { animation: float-pulse 7s ease-in-out infinite; }
    `}</style>

  <svg width="860" height="200" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="g1" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(110,20,210,0.72)" />
        <stop offset="40%" stopColor="rgba(90,15,180,0.35)" />
        <stop offset="70%" stopColor="rgba(90,15,180,0)" />
      </radialGradient>
      <radialGradient id="g2" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(40,60,255,0.6)" />
        <stop offset="45%" stopColor="rgba(30,50,200,0.25)" />
        <stop offset="70%" stopColor="rgba(30,50,200,0)" />
      </radialGradient>
      <radialGradient id="g3" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(0,130,255,0.45)" />
        <stop offset="50%" stopColor="rgba(0,100,220,0.18)" />
        <stop offset="70%" stopColor="rgba(0,100,220,0)" />
      </radialGradient>
      <radialGradient id="g4" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(0,190,230,0.32)" />
        <stop offset="70%" stopColor="rgba(0,190,230,0)" />
      </radialGradient>
      <radialGradient id="g5" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(90,30,200,0.38)" />
        <stop offset="70%" stopColor="rgba(90,30,200,0)" />
      </radialGradient>
      <radialGradient id="g6" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(160,30,255,0.55)" />
        <stop offset="45%" stopColor="rgba(130,20,220,0.22)" />
        <stop offset="70%" stopColor="rgba(130,20,220,0)" />
      </radialGradient>
      <radialGradient id="g7" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(20,60,255,0.42)" />
        <stop offset="50%" stopColor="rgba(10,40,200,0.16)" />
        <stop offset="70%" stopColor="rgba(10,40,200,0)" />
      </radialGradient>
      <radialGradient id="g8" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(0,170,255,0.40)" />
        <stop offset="50%" stopColor="rgba(0,130,220,0.15)" />
        <stop offset="70%" stopColor="rgba(0,130,220,0)" />
      </radialGradient>
    </defs>

    <ellipse id="glow-1" cx="180" cy="230" rx="260" ry="190" fill="url(#g1)" />
    <ellipse id="glow-2" cx="300" cy="240" rx="220" ry="160" fill="url(#g2)" />
    <ellipse id="glow-3" cx="420" cy="240" rx="180" ry="140" fill="url(#g3)" />
    <ellipse id="glow-4" cx="550" cy="250" rx="150" ry="120" fill="url(#g4)" />
    <ellipse id="glow-5" cx="750" cy="250" rx="130" ry="110" fill="url(#g5)" />
    <ellipse id="glow-6" cx="300" cy="240" rx="180" ry="140" fill="url(#g6)" />
    <ellipse id="glow-7" cx="490" cy="230" rx="220" ry="170" fill="url(#g7)" />
    <ellipse id="glow-8" cx="590" cy="250" rx="150" ry="130" fill="url(#g8)" />
  </svg>

  <div style={{
    position: 'absolute', left: 48, top: 52, width: 96, height: 96,
    borderRadius: 48, background: 'linear-gradient(135deg, #526fae, #a9bbdc)',
    display: 'flex', alignItems: 'center', justifyContent: 'center',
  }}>
    <img src={github?.user?.avatarUrl ?? 'https://github.com/heliynn.png'} width={88} height={88} style={{ borderRadius: 44 }} />
  </div>

  <div style={{ display:'flex', flexDirection:'column', marginLeft:168, gap:8 }}>
    <div style={{ display:'flex', fontSize:38, fontWeight:800, color:'#ffffff', letterSpacing:'-1px', lineHeight:1 }}>
      { 'vanilla' }
    </div>
    <div style={{ display:'flex', fontSize:15, color:'rgba(180,165,255,0.8)', fontWeight:400, letterSpacing:'0.3px' }}>
      {'servyy / servfur · digital creations & little experiments'}
    </div>
    <div style={{ display:'flex', gap:8, marginTop:6, flexWrap: 'wrap' }}>
      {((github && github.languages && github.languages.length > 0)
        ? github.languages.slice(0, 4).map(function(l) { return l.name; })
        : ['readme-aura', 'other technologies']
      ).map(function(tag, i) {
        return (
          <div key={tag + '-' + i} style={{
            display:'flex', padding:'4px 12px', borderRadius:20,
            background:'rgba(80,40,220,0.18)', border:'1px solid rgba(100,70,240,0.32)',
            color:'rgba(205,195,255,0.85)', fontSize:12, fontWeight:600,
          }}>{tag}</div>
        );
      })}
    </div>
  </div>
</div>
```

```aura width=860 height=22 link="https://collectioneur.github.io/readme-aura/"
  <div style={{ display: 'flex', justifyContent: 'center', alignItems: 'center', width: '100%', height: '100%', padding: 0, margin: 0 }}>
    <span style={{ fontSize: 12, lineHeight: 1, color: 'rgba(150,140,200,0.55)', fontWeight: 500, letterSpacing: '0.4px' }}>powered by readme-aura</span>
  </div>
```

```aura width=860 height=48
<div style={{
  width: '100%', height: '100%',
  background: 'linear-gradient(90deg, #090F1E 0%, #0E1830 50%, #090F1E 100%)',
  display: 'flex', alignItems: 'center', justifyContent: 'center',
  position: 'relative', overflow: 'hidden', borderRadius: 16,
  border: '1px solid rgba(145,174,234,0.20)'
}}>

  <style>{`
    @keyframes cel-breathe {
      0%, 100% { opacity: 0.55; }
      50% { opacity: 1; }
    }
    @keyframes cel-twinkle {
      0%, 100% { opacity: 0.35; }
      50% { opacity: 0.9; }
    }
    #cel-glow { animation: cel-breathe 9s ease-in-out infinite; }
    #cel-moon { animation: cel-breathe 7s ease-in-out infinite; }
    #cel-star-l, #cel-star-r { animation: cel-breathe 5.5s ease-in-out infinite; }
    #cel-dot-1, #cel-dot-3 { animation: cel-twinkle 6s ease-in-out infinite; }
    #cel-dot-2, #cel-dot-4 { animation: cel-twinkle 7.5s ease-in-out infinite reverse; }
  `}</style>

  <svg width="860" height="48" viewBox="0 0 860 48" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="cel-halo" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(145,174,234,0.40)" />
        <stop offset="45%" stopColor="rgba(169,154,219,0.18)" />
        <stop offset="100%" stopColor="rgba(169,154,219,0)" />
      </radialGradient>
      <linearGradient id="cel-line-l" x1="0%" y1="0%" x2="100%" y2="0%">
        <stop offset="0%" stopColor="rgba(145,174,234,0)" />
        <stop offset="100%" stopColor="rgba(199,214,245,0.60)" />
      </linearGradient>
      <linearGradient id="cel-line-r" x1="0%" y1="0%" x2="100%" y2="0%">
        <stop offset="0%" stopColor="rgba(199,214,245,0.60)" />
        <stop offset="100%" stopColor="rgba(145,174,234,0)" />
      </linearGradient>
      <mask id="cel-moon-mask">
        <rect x="0" y="0" width="860" height="48" fill="black" />
        <circle cx="433" cy="24" r="8.2" fill="white" />
        <circle cx="436.5" cy="21.3" r="7.2" fill="black" />
      </mask>
    </defs>

    <ellipse id="cel-glow" cx="430" cy="24" rx="96" ry="24" fill="url(#cel-halo)" />

    <line x1="72" y1="24" x2="394" y2="24" stroke="url(#cel-line-l)" strokeWidth="1" />
    <line x1="466" y1="24" x2="788" y2="24" stroke="url(#cel-line-r)" strokeWidth="1" />

    <circle id="cel-dot-1" cx="150" cy="24" r="1.4" fill="#AFC2E8" />
    <circle id="cel-dot-2" cx="318" cy="24" r="1.1" fill="#A99ADB" />
    <circle cx="232" cy="24" r="1" fill="#91AEEA" opacity="0.7" />
    <circle id="cel-dot-3" cx="710" cy="24" r="1.4" fill="#AFC2E8" />
    <circle id="cel-dot-4" cx="542" cy="24" r="1.1" fill="#A99ADB" />
    <circle cx="628" cy="24" r="1" fill="#91AEEA" opacity="0.7" />

    <path id="cel-star-l" d="M 404 16.5 L 406.3 21.7 L 411.5 24 L 406.3 26.3 L 404 31.5 L 401.7 26.3 L 396.5 24 L 401.7 21.7 Z" fill="#DCE7FF" opacity="0.88" />
    <path id="cel-star-r" d="M 456 16.5 L 458.3 21.7 L 463.5 24 L 458.3 26.3 L 456 31.5 L 453.7 26.3 L 448.5 24 L 453.7 21.7 Z" fill="#DCE7FF" opacity="0.88" />
    <circle cx="386" cy="24" r="1.5" fill="#91AEEA" opacity="0.85" />
    <circle cx="474" cy="24" r="1.5" fill="#91AEEA" opacity="0.85" />

    <g id="cel-moon">
      <circle cx="437" cy="24" r="8" fill="rgba(145,174,234,0.16)" />
      <g mask="url(#cel-moon-mask)">
        <rect x="422" y="13" width="24" height="22" fill="#DCE7FF" />
      </g>
    </g>
  </svg>
</div>
```

<div align="center">

### ୨୧ technologies

<sub><i>a small constellation of languages &amp; tools i keep close</i></sub>

<br/>

<p align="center">
  <img alt="C++" height="28" src="https://img.shields.io/badge/C%2B%2B-8FAEE8?style=for-the-badge&logo=cplusplus&logoColor=0B1224" />&nbsp;
  <img alt="C#" height="28" src="https://img.shields.io/badge/C%23-A99ADB?style=for-the-badge&logo=dotnet&logoColor=0B1224" />&nbsp;
  <img alt="HTML" height="28" src="https://img.shields.io/badge/HTML-C9D5EE?style=for-the-badge&logo=html5&logoColor=0B1224" />&nbsp;
  <img alt="JavaScript" height="28" src="https://img.shields.io/badge/JavaScript-B7C4E2?style=for-the-badge&logo=javascript&logoColor=0B1224" />&nbsp;
  <img alt="CSS" height="28" src="https://img.shields.io/badge/CSS-7E9BD4?style=for-the-badge&logo=css&logoColor=0B1224" />&nbsp;
  <img alt="Python" height="28" src="https://img.shields.io/badge/Python-BFB2E2?style=for-the-badge&logo=python&logoColor=0B1224" />
</p>

<p align="center">
  <img alt="Readme Aura" height="28" src="https://img.shields.io/badge/Readme%20Aura-22314F?style=for-the-badge&logo=readme&logoColor=DCE7FF" />&nbsp;
  <img alt="GitHub Actions" height="28" src="https://img.shields.io/badge/GitHub%20Actions-22314F?style=for-the-badge&logo=githubactions&logoColor=DCE7FF" />&nbsp;
  <img alt="Markdown" height="28" src="https://img.shields.io/badge/Markdown-22314F?style=for-the-badge&logo=markdown&logoColor=DCE7FF" />&nbsp;
  <img alt="SVG" height="28" src="https://img.shields.io/badge/SVG-22314F?style=for-the-badge&logo=svg&logoColor=DCE7FF" />
</p>

</div>

```aura width=860 height=48
<div style={{
  width: '100%', height: '100%',
  background: 'linear-gradient(90deg, #090F1E 0%, #0E1830 50%, #090F1E 100%)',
  display: 'flex', alignItems: 'center', justifyContent: 'center',
  position: 'relative', overflow: 'hidden', borderRadius: 16,
  border: '1px solid rgba(145,174,234,0.20)'
}}>

  <style>{`
    @keyframes cel-breathe {
      0%, 100% { opacity: 0.55; }
      50% { opacity: 1; }
    }
    @keyframes cel-twinkle {
      0%, 100% { opacity: 0.35; }
      50% { opacity: 0.9; }
    }
    #cel-glow { animation: cel-breathe 9s ease-in-out infinite; }
    #cel-moon { animation: cel-breathe 7s ease-in-out infinite; }
    #cel-star-l, #cel-star-r { animation: cel-breathe 5.5s ease-in-out infinite; }
    #cel-dot-1, #cel-dot-3 { animation: cel-twinkle 6s ease-in-out infinite; }
    #cel-dot-2, #cel-dot-4 { animation: cel-twinkle 7.5s ease-in-out infinite reverse; }
  `}</style>

  <svg width="860" height="48" viewBox="0 0 860 48" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="cel-halo" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(145,174,234,0.40)" />
        <stop offset="45%" stopColor="rgba(169,154,219,0.18)" />
        <stop offset="100%" stopColor="rgba(169,154,219,0)" />
      </radialGradient>
      <linearGradient id="cel-line-l" x1="0%" y1="0%" x2="100%" y2="0%">
        <stop offset="0%" stopColor="rgba(145,174,234,0)" />
        <stop offset="100%" stopColor="rgba(199,214,245,0.60)" />
      </linearGradient>
      <linearGradient id="cel-line-r" x1="0%" y1="0%" x2="100%" y2="0%">
        <stop offset="0%" stopColor="rgba(199,214,245,0.60)" />
        <stop offset="100%" stopColor="rgba(145,174,234,0)" />
      </linearGradient>
      <mask id="cel-moon-mask">
        <rect x="0" y="0" width="860" height="48" fill="black" />
        <circle cx="433" cy="24" r="8.2" fill="white" />
        <circle cx="436.5" cy="21.3" r="7.2" fill="black" />
      </mask>
    </defs>

    <ellipse id="cel-glow" cx="430" cy="24" rx="96" ry="24" fill="url(#cel-halo)" />

    <line x1="72" y1="24" x2="394" y2="24" stroke="url(#cel-line-l)" strokeWidth="1" />
    <line x1="466" y1="24" x2="788" y2="24" stroke="url(#cel-line-r)" strokeWidth="1" />

    <circle id="cel-dot-1" cx="150" cy="24" r="1.4" fill="#AFC2E8" />
    <circle id="cel-dot-2" cx="318" cy="24" r="1.1" fill="#A99ADB" />
    <circle cx="232" cy="24" r="1" fill="#91AEEA" opacity="0.7" />
    <circle id="cel-dot-3" cx="710" cy="24" r="1.4" fill="#AFC2E8" />
    <circle id="cel-dot-4" cx="542" cy="24" r="1.1" fill="#A99ADB" />
    <circle cx="628" cy="24" r="1" fill="#91AEEA" opacity="0.7" />

    <path id="cel-star-l" d="M 404 16.5 L 406.3 21.7 L 411.5 24 L 406.3 26.3 L 404 31.5 L 401.7 26.3 L 396.5 24 L 401.7 21.7 Z" fill="#DCE7FF" opacity="0.88" />
    <path id="cel-star-r" d="M 456 16.5 L 458.3 21.7 L 463.5 24 L 458.3 26.3 L 456 31.5 L 453.7 26.3 L 448.5 24 L 453.7 21.7 Z" fill="#DCE7FF" opacity="0.88" />
    <circle cx="386" cy="24" r="1.5" fill="#91AEEA" opacity="0.85" />
    <circle cx="474" cy="24" r="1.5" fill="#91AEEA" opacity="0.85" />

    <g id="cel-moon">
      <circle cx="437" cy="24" r="8" fill="rgba(145,174,234,0.16)" />
      <g mask="url(#cel-moon-mask)">
        <rect x="422" y="13" width="24" height="22" fill="#DCE7FF" />
      </g>
    </g>
  </svg>
</div>
```

<div align="center">

### ୨୧ github activity

<img src="https://github-stats-extended.vercel.app/api?username=heliynn&bg_color=0B1224&title_color=DCE7FF&text_color=AFC2E8&icon_color=91AEEA&border_color=344B70&hide_border=false" height="165" />

<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=heliynn&layout=compact&bg_color=0B1224&title_color=DCE7FF&text_color=AFC2E8&border_color=344B70&hide_border=false" height="165" />

</div>
