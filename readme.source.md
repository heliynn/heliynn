```aura width=860 height=240 inline align=center link="https://servyy.pages.dev/"
<div style={{
  width: '100%', height: '100%',
  background: 'linear-gradient(135deg, #070C18 0%, #0C1730 48%, #151233 100%)',
  display: 'flex', flexDirection: 'column', alignItems: 'center', justifyContent: 'center',
  position: 'relative', overflow: 'hidden', borderRadius: 20,
  border: '1px solid rgba(145,174,234,0.20)', fontFamily: 'Inter'
}}>

  <style>{`
    @keyframes hv-twinkle { 0%, 100% { opacity: 0.22; } 50% { opacity: 0.95; } }
    @keyframes hv-breathe { 0%, 100% { opacity: 0.55; } 50% { opacity: 1; } }
    #hv-glow-l { animation: hv-breathe 12s ease-in-out infinite; }
    #hv-glow-r { animation: hv-breathe 15s ease-in-out infinite reverse; }
    #hv-halo { animation: hv-breathe 10s ease-in-out infinite; }
    #hv-t1, #hv-t4, #hv-t7 { animation: hv-twinkle 5s ease-in-out infinite; }
    #hv-t2, #hv-t5 { animation: hv-twinkle 7s ease-in-out infinite reverse; }
    #hv-t3, #hv-t6 { animation: hv-twinkle 6s ease-in-out infinite; }
    #hv-moon { animation: hv-breathe 8s ease-in-out infinite; }
  `}</style>

  <svg width="860" height="240" viewBox="0 0 860 240" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="hv-g-halo" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(145,174,234,0.26)" />
        <stop offset="55%" stopColor="rgba(169,154,219,0.09)" />
        <stop offset="100%" stopColor="rgba(169,154,219,0)" />
      </radialGradient>
      <radialGradient id="hv-g-left" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(55,96,190,0.38)" />
        <stop offset="100%" stopColor="rgba(55,96,190,0)" />
      </radialGradient>
      <radialGradient id="hv-g-right" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(150,110,220,0.30)" />
        <stop offset="100%" stopColor="rgba(150,110,220,0)" />
      </radialGradient>
      <radialGradient id="hv-moon-glow" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(145,174,234,0.26)" />
        <stop offset="100%" stopColor="rgba(145,174,234,0)" />
      </radialGradient>
      <mask id="hv-moon-mask">
        <rect x="690" y="10" width="100" height="90" fill="black" />
        <circle cx="744" cy="52" r="13.5" fill="white" />
        <circle cx="750.5" cy="46.5" r="11.6" fill="black" />
      </mask>
    </defs>

    <ellipse id="hv-glow-l" cx="40" cy="210" rx="250" ry="160" fill="url(#hv-g-left)" />
    <ellipse id="hv-glow-r" cx="820" cy="30" rx="240" ry="150" fill="url(#hv-g-right)" />
    <ellipse id="hv-halo" cx="430" cy="114" rx="330" ry="86" fill="url(#hv-g-halo)" />

    <ellipse cx="430" cy="126" rx="322" ry="76" fill="none" stroke="rgba(145,174,234,0.10)" strokeWidth="1" />
    <ellipse cx="430" cy="126" rx="252" ry="58" fill="none" stroke="rgba(169,154,219,0.08)" strokeWidth="1" />

    <circle id="hv-t1" cx="104" cy="44" r="1.3" fill="#DCE7FF" />
    <circle cx="162" cy="86" r="0.9" fill="#AFC2E8" opacity="0.75" />
    <circle id="hv-t2" cx="226" cy="36" r="1.1" fill="#A99ADB" />
    <circle cx="296" cy="58" r="0.8" fill="#91AEEA" opacity="0.7" />
    <circle id="hv-t3" cx="334" cy="190" r="1.1" fill="#AFC2E8" />
    <circle cx="208" cy="206" r="0.9" fill="#DCE7FF" opacity="0.65" />
    <circle id="hv-t4" cx="132" cy="164" r="1.2" fill="#AFC2E8" />
    <circle id="hv-t5" cx="584" cy="34" r="1.1" fill="#A99ADB" />
    <circle cx="642" cy="72" r="0.8" fill="#91AEEA" opacity="0.7" />
    <circle id="hv-t6" cx="692" cy="196" r="1.2" fill="#AFC2E8" />
    <circle cx="752" cy="142" r="0.9" fill="#DCE7FF" opacity="0.7" />
    <circle id="hv-t7" cx="794" cy="198" r="1.1" fill="#A99ADB" />
    <circle cx="540" cy="208" r="0.8" fill="#91AEEA" opacity="0.7" />
    <circle cx="86" cy="112" r="0.8" fill="#DCE7FF" opacity="0.6" />
    <circle cx="806" cy="88" r="0.9" fill="#AFC2E8" opacity="0.65" />

    <path d="M 132 190 L 134.2 195.8 L 140 198 L 134.2 200.2 L 132 206 L 129.8 200.2 L 124 198 L 129.8 195.8 Z" fill="#DCE7FF" opacity="0.75" />
    <path d="M 716 184 L 718 189 L 723 191 L 718 193 L 716 198 L 714 193 L 709 191 L 714 189 Z" fill="#DCE7FF" opacity="0.75" />
    <path d="M 768 62 L 769.6 66 L 773.6 67.6 L 769.6 69.2 L 768 73.2 L 766.4 69.2 L 762.4 67.6 L 766.4 66 Z" fill="#AFC2E8" opacity="0.7" />

    <g id="hv-moon">
      <circle cx="744" cy="52" r="34" fill="url(#hv-moon-glow)" />
      <g mask="url(#hv-moon-mask)">
        <rect x="720" y="28" width="48" height="48" fill="#DCE7FF" />
      </g>
    </g>
  </svg>

  <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', position: 'relative' }}>
    <div style={{ display: 'flex', fontSize: 64, fontWeight: 800, color: '#F7F9FF', letterSpacing: '-1.5px', lineHeight: 1 }}>
      { 'vanilla' }
    </div>
    <div style={{ display: 'flex', fontSize: 11.5, fontWeight: 500, color: 'rgba(201,213,238,0.72)', letterSpacing: '5.5px', marginTop: 16, paddingLeft: 5 }}>
      { 'DESIGN · CODE · DREAM' }
    </div>
    <div style={{ display: 'flex', gap: 8, marginTop: 22 }}>
      {['maniac', 'perfectionist', 'dev'].map(function(t) {
        return (
          <div key={t} style={{
            display: 'flex', padding: '5px 14px', borderRadius: 20,
            background: 'rgba(145,174,234,0.07)', border: '1px solid rgba(145,174,234,0.22)',
            color: 'rgba(220,231,255,0.86)', fontSize: 11, fontWeight: 500, letterSpacing: '0.3px'
          }}>{t}</div>
        );
      })}
    </div>
  </div>
</div>
```

<p align="center"><sub>✧ ─────────── ୨୧ ─────────── ✧</sub></p>

```aura width=860 height=280 inline align=center
<div style={{ width: '100%', height: '100%', display: 'flex', gap: 14, fontFamily: 'Inter' }}>

  <div style={{
    width: 620, height: 280, borderRadius: 20, overflow: 'hidden', position: 'relative', display: 'flex',
    background: 'linear-gradient(140deg, #0A1224 0%, #1A1B45 34%, #3B225A 62%, #6A305E 86%, #38203F 100%)',
    border: '1px solid rgba(190,160,235,0.20)'
  }}>
    <style>{`
      @keyframes bt-twinkle { 0%, 100% { opacity: 0.25; } 50% { opacity: 0.9; } }
      @keyframes bt-breathe { 0%, 100% { opacity: 0.6; } 50% { opacity: 1; } }
      #bt-rose { animation: bt-breathe 13s ease-in-out infinite; }
      #bt-blue { animation: bt-breathe 11s ease-in-out infinite reverse; }
      #bt-s1, #bt-s4, #bt-s7 { animation: bt-twinkle 5.5s ease-in-out infinite; }
      #bt-s2, #bt-s5 { animation: bt-twinkle 7.5s ease-in-out infinite reverse; }
      #bt-s3, #bt-s6 { animation: bt-twinkle 6.5s ease-in-out infinite; }
      #ov-d1, #ov-d4 { animation: bt-twinkle 6s ease-in-out infinite; }
      #ov-d2, #ov-d5 { animation: bt-twinkle 7.5s ease-in-out infinite reverse; }
      #ov-star-a, #ov-star-b, #ov-gold-glow { animation: bt-breathe 8s ease-in-out infinite; }
    `}</style>
    <svg width="620" height="280" viewBox="0 0 620 280" style={{ position: 'absolute', top: 0, left: 0 }}>
      <defs>
        <radialGradient id="bt-g-rose" cx="50%" cy="50%" r="50%">
          <stop offset="0%" stopColor="rgba(232,142,166,0.62)" />
          <stop offset="45%" stopColor="rgba(196,102,150,0.24)" />
          <stop offset="100%" stopColor="rgba(196,102,150,0)" />
        </radialGradient>
        <radialGradient id="bt-g-blue" cx="50%" cy="50%" r="50%">
          <stop offset="0%" stopColor="rgba(70,110,205,0.45)" />
          <stop offset="100%" stopColor="rgba(70,110,205,0)" />
        </radialGradient>
        <radialGradient id="bt-g-violet" cx="50%" cy="50%" r="50%">
          <stop offset="0%" stopColor="rgba(160,110,230,0.30)" />
          <stop offset="100%" stopColor="rgba(160,110,230,0)" />
        </radialGradient>
        <radialGradient id="bt-moon-glow" cx="50%" cy="50%" r="50%">
          <stop offset="0%" stopColor="rgba(220,231,255,0.22)" />
          <stop offset="100%" stopColor="rgba(220,231,255,0)" />
        </radialGradient>
        <mask id="bt-moon-mask">
          <rect x="480" y="20" width="100" height="90" fill="black" />
          <circle cx="536" cy="60" r="20" fill="white" />
          <circle cx="545" cy="52" r="17.2" fill="black" />
        </mask>
      </defs>

      <ellipse id="bt-rose" cx="430" cy="255" rx="270" ry="110" fill="url(#bt-g-rose)" />
      <ellipse id="bt-blue" cx="70" cy="150" rx="240" ry="170" fill="url(#bt-g-blue)" />
      <ellipse id="bt-rose" cx="530" cy="130" rx="200" ry="120" fill="url(#bt-g-violet)" />

      <ellipse cx="410" cy="150" rx="236" ry="86" fill="none" stroke="rgba(244,247,255,0.14)" strokeWidth="1" />
      <ellipse cx="410" cy="150" rx="170" ry="60" fill="none" stroke="rgba(244,247,255,0.10)" strokeWidth="1" />
      <ellipse cx="410" cy="150" rx="304" ry="112" fill="none" stroke="rgba(244,247,255,0.07)" strokeWidth="1" />

      <circle id="bt-s1" cx="92" cy="52" r="1.5" fill="#F4F7FF" />
      <circle cx="146" cy="96" r="1" fill="#F4F7FF" opacity="0.7" />
      <circle id="bt-s2" cx="238" cy="40" r="1.2" fill="#F4F7FF" />
      <circle cx="306" cy="76" r="0.9" fill="#DCE7FF" opacity="0.65" />
      <circle id="bt-s3" cx="372" cy="46" r="1.1" fill="#F4F7FF" />
      <circle cx="454" cy="86" r="1" fill="#F4F7FF" opacity="0.7" />
      <circle id="bt-s4" cx="586" cy="36" r="1.2" fill="#F4F7FF" />
      <circle cx="572" cy="148" r="0.9" fill="#F4F7FF" opacity="0.65" />
      <circle id="bt-s5" cx="126" cy="210" r="1.2" fill="#F4F7FF" />
      <circle id="bt-s6" cx="248" cy="132" r="0.9" fill="#F4F7FF" opacity="0.7" />
      <circle cx="342" cy="102" r="0.8" fill="#F4F7FF" opacity="0.6" />
      <circle id="bt-s7" cx="500" cy="44" r="1" fill="#F4F7FF" />
      <circle cx="598" cy="212" r="0.9" fill="#F4F7FF" opacity="0.65" />

      <path d="M 352 118 L 354.5 124.5 L 361 127 L 354.5 129.5 L 352 136 L 349.5 129.5 L 343 127 L 349.5 124.5 Z" fill="#F4F7FF" opacity="0.8" />
      <path d="M 492 186 L 494.2 191.8 L 500 194 L 494.2 196.2 L 492 202 L 489.8 196.2 L 484 194 L 489.8 191.8 Z" fill="#F4F7FF" opacity="0.8" />
      <path d="M 274 112 L 275.6 116 L 279.6 117.6 L 275.6 119.2 L 274 123.2 L 272.4 119.2 L 268.4 117.6 L 272.4 116 Z" fill="#DCE7FF" opacity="0.75" />

      <g>
        <circle cx="536" cy="60" r="42" fill="url(#bt-moon-glow)" />
        <g mask="url(#bt-moon-mask)">
          <rect x="510" y="34" width="56" height="56" fill="#F4F7FF" opacity="0.9" />
        </g>
      </g>

      <path d="M 18 40 L 18 18 L 40 18" fill="none" stroke="rgba(244,247,255,0.28)" strokeWidth="1.3" />
      <path d="M 602 240 L 602 262 L 580 262" fill="none" stroke="rgba(244,247,255,0.28)" strokeWidth="1.3" />
      <path d="M 35 27.5 L 36.4 31.6 L 40.5 33 L 36.4 34.4 L 35 38.5 L 33.6 34.4 L 29.5 33 L 33.6 31.6 Z" fill="#F2C879" />
    </svg>

    <div style={{ position: 'absolute', left: 46, top: 26, display: 'flex', alignItems: 'center' }}>
      <div style={{ display: 'flex', fontSize: 10.5, fontWeight: 600, color: 'rgba(244,215,170,0.86)', letterSpacing: '3.2px' }}>{ 'SERVYY / SERVFUR' }</div>
    </div>

    <div style={{ position: 'absolute', left: 30, bottom: 28, display: 'flex', flexDirection: 'column' }}>
      <div style={{ display: 'flex', fontSize: 36, fontWeight: 800, color: '#F7F9FF', letterSpacing: '-0.8px', lineHeight: 1.14 }}>{ 'digital creations' }</div>
      <div style={{ display: 'flex', fontSize: 36, fontWeight: 800, color: 'rgba(247,249,255,0.93)', letterSpacing: '-0.8px', lineHeight: 1.14 }}>{ '& little experiments' }</div>
      <div style={{ display: 'flex', fontSize: 12.5, fontWeight: 400, color: 'rgba(232,222,248,0.70)', letterSpacing: '0.4px', marginTop: 12 }}>{ '· made quietly, shared openly ·' }</div>
    </div>
  </div>

  <div style={{ width: 226, height: 280, display: 'flex', flexDirection: 'column', gap: 14 }}>

    <div style={{
      width: 226, height: 133, borderRadius: 20, overflow: 'hidden', position: 'relative', display: 'flex',
      background: 'linear-gradient(145deg, #10254A 0%, #1E447F 46%, #4E7CC4 100%)',
      border: '1px solid rgba(190,215,255,0.22)'
    }}>
      <div style={{ position: 'absolute', left: 20, bottom: 18, display: 'flex', flexDirection: 'column' }}>
        <div style={{ display: 'flex', fontSize: 12, fontWeight: 700, color: '#F4F7FF', letterSpacing: '2.4px' }}>{ 'OPEN SOURCE' }</div>
        <div style={{ display: 'flex', fontSize: 10.5, fontWeight: 400, color: 'rgba(244,247,255,0.74)', letterSpacing: '0.3px', marginTop: 5 }}>{ 'github.com/heliynn' }</div>
      </div>
    </div>

    <div style={{
      width: 226, height: 133, borderRadius: 20, overflow: 'hidden', position: 'relative', display: 'flex',
      background: 'linear-gradient(145deg, #0A1122 0%, #111A36 58%, #1B2248 100%)',
      border: '1px solid rgba(145,174,234,0.20)'
    }}>
      <div style={{ position: 'absolute', left: 0, right: 0, top: 76, display: 'flex', flexDirection: 'column', alignItems: 'center' }}>
        <div style={{ display: 'flex', fontSize: 11.5, fontWeight: 700, color: '#F2C879', letterSpacing: '2.8px', paddingLeft: 3 }}>{ 'PORTFOLIO' }</div>
        <div style={{ display: 'flex', fontSize: 10.5, fontWeight: 400, color: 'rgba(220,231,255,0.70)', letterSpacing: '0.3px', marginTop: 5 }}>{ 'servyy.pages.dev' }</div>
      </div>
    </div>

  </div>

  <svg width="860" height="280" viewBox="0 0 860 280" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="ov-gold" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(242,200,121,0.42)" />
        <stop offset="55%" stopColor="rgba(242,200,121,0.11)" />
        <stop offset="100%" stopColor="rgba(242,200,121,0)" />
      </radialGradient>
    </defs>

    <ellipse cx="747" cy="68" rx="78" ry="30" fill="none" stroke="rgba(244,247,255,0.16)" strokeWidth="1" />
    <circle id="ov-d1" cx="676" cy="100" r="1.1" fill="#F4F7FF" opacity="0.85" />
    <circle cx="722" cy="24" r="0.9" fill="#F4F7FF" opacity="0.75" />
    <circle id="ov-d2" cx="802" cy="26" r="1.2" fill="#F4F7FF" opacity="0.9" />
    <circle cx="836" cy="74" r="0.9" fill="#F4F7FF" opacity="0.7" />
    <circle cx="784" cy="112" r="1" fill="#F4F7FF" opacity="0.75" />
    <circle cx="660" cy="62" r="0.8" fill="#F4F7FF" opacity="0.65" />
    <path id="ov-star-a" d="M 822 96 L 824 101.3 L 829.3 103.3 L 824 105.3 L 822 110.6 L 820 105.3 L 814.7 103.3 L 820 101.3 Z" fill="#F4F7FF" opacity="0.88" />

    <circle cx="664" cy="25" r="14" fill="none" stroke="rgba(244,247,255,0.86)" strokeWidth="1.6" />
    <circle cx="664" cy="25" r="8" fill="none" stroke="rgba(244,247,255,0.74)" strokeWidth="1.3" />
    <circle cx="664" cy="25" r="3.4" fill="#F2C879" />
    <line x1="664" y1="6" x2="664" y2="12" stroke="rgba(244,247,255,0.78)" strokeWidth="1.3" />
    <line x1="664" y1="38" x2="664" y2="44" stroke="rgba(244,247,255,0.78)" strokeWidth="1.3" />
    <line x1="645" y1="25" x2="651" y2="25" stroke="rgba(244,247,255,0.78)" strokeWidth="1.3" />
    <line x1="677" y1="25" x2="683" y2="25" stroke="rgba(244,247,255,0.78)" strokeWidth="1.3" />
    <path d="M 840 16 L 840 28 L 828 28" fill="none" stroke="rgba(244,247,255,0.32)" strokeWidth="1.2" />

    <circle id="ov-gold-glow" cx="747" cy="192" r="46" fill="url(#ov-gold)" />
    <ellipse cx="747" cy="197" rx="82" ry="28" fill="none" stroke="rgba(242,200,121,0.16)" strokeWidth="1" />
    <circle id="ov-d4" cx="662" cy="175" r="1" fill="#DCE7FF" opacity="0.7" />
    <circle cx="688" cy="235" r="0.9" fill="#DCE7FF" opacity="0.55" />
    <circle id="ov-d5" cx="826" cy="177" r="1.1" fill="#DCE7FF" opacity="0.7" />
    <circle cx="812" cy="241" r="0.9" fill="#DCE7FF" opacity="0.6" />
    <circle cx="832" cy="211" r="0.8" fill="#A99ADB" opacity="0.7" />
    <circle cx="676" cy="199" r="0.8" fill="#A99ADB" opacity="0.6" />
    <path id="ov-star-b" d="M 747 172 L 751.8 185.4 L 766 185.8 L 754.8 194.5 L 758.8 208.2 L 747 200.2 L 735.2 208.2 L 739.2 194.5 L 728 185.8 L 742.2 185.4 Z" fill="#F2C879" />
    <path d="M 806 173 L 807.4 177 L 811.4 178.4 L 807.4 179.8 L 806 183.8 L 804.6 179.8 L 800.6 178.4 L 804.6 177 Z" fill="#DCE7FF" opacity="0.8" />
    <path d="M 692 181 L 693.1 184 L 696 185.1 L 693.1 186.2 L 692 189.2 L 690.9 186.2 L 688 185.1 L 690.9 184 Z" fill="#F2C879" opacity="0.75" />
    <path d="M 652 259 L 652 267 L 660 267" fill="none" stroke="rgba(145,174,234,0.36)" strokeWidth="1.2" />
    <path d="M 842 167 L 842 159 L 834 159" fill="none" stroke="rgba(145,174,234,0.36)" strokeWidth="1.2" />
  </svg>
</div>
```

<p align="center"><sub>✦ ・ ☾ ・ ✦</sub></p>

```aura width=860 height=200 inline align=center
<div style={{
  width: '100%', height: '100%',
  background: 'linear-gradient(135deg, #080E1C 0%, #0D1730 50%, #11152C 100%)',
  display: 'flex', flexDirection: 'column', alignItems: 'center', justifyContent: 'center',
  position: 'relative', overflow: 'hidden', borderRadius: 20,
  border: '1px solid rgba(145,174,234,0.18)', fontFamily: 'Inter'
}}>
  <style>{`
    @keyframes st-twinkle { 0%, 100% { opacity: 0.25; } 50% { opacity: 0.9; } }
    #st-k1, #st-k4 { animation: st-twinkle 6s ease-in-out infinite; }
    #st-k2, #st-k5 { animation: st-twinkle 7.5s ease-in-out infinite reverse; }
    #st-k3 { animation: st-twinkle 5s ease-in-out infinite; }
  `}</style>
  <svg width="860" height="200" viewBox="0 0 860 200" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="st-g-center" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(145,174,234,0.18)" />
        <stop offset="60%" stopColor="rgba(169,154,219,0.06)" />
        <stop offset="100%" stopColor="rgba(169,154,219,0)" />
      </radialGradient>
      <radialGradient id="st-g-corner" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(150,110,220,0.22)" />
        <stop offset="100%" stopColor="rgba(150,110,220,0)" />
      </radialGradient>
    </defs>
    <ellipse cx="430" cy="104" rx="360" ry="90" fill="url(#st-g-center)" />
    <ellipse cx="820" cy="190" rx="200" ry="130" fill="url(#st-g-corner)" />

    <circle id="st-k1" cx="70" cy="44" r="1.2" fill="#DCE7FF" />
    <circle cx="118" cy="148" r="0.9" fill="#AFC2E8" opacity="0.65" />
    <circle id="st-k2" cx="168" cy="68" r="1" fill="#A99ADB" />
    <circle id="st-k3" cx="236" cy="164" r="1.1" fill="#AFC2E8" />
    <circle cx="304" cy="34" r="0.8" fill="#91AEEA" opacity="0.7" />
    <circle id="st-k4" cx="562" cy="36" r="1" fill="#DCE7FF" />
    <circle cx="628" cy="160" r="0.9" fill="#A99ADB" opacity="0.7" />
    <circle id="st-k5" cx="702" cy="56" r="1.2" fill="#AFC2E8" />
    <circle cx="758" cy="142" r="0.8" fill="#DCE7FF" opacity="0.65" />
    <circle cx="800" cy="70" r="0.9" fill="#91AEEA" opacity="0.7" />

    <path d="M 362 38 L 363.8 42.6 L 368.4 44.4 L 363.8 46.2 L 362 50.8 L 360.2 46.2 L 355.6 44.4 L 360.2 42.6 Z" fill="#DCE7FF" opacity="0.7" />
    <path d="M 498 38 L 499.8 42.6 L 504.4 44.4 L 499.8 46.2 L 498 50.8 L 496.2 46.2 L 491.6 44.4 L 496.2 42.6 Z" fill="#DCE7FF" opacity="0.7" />

    <path d="M 20 42 L 20 20 L 42 20" fill="none" stroke="rgba(145,174,234,0.30)" strokeWidth="1.3" />
    <path d="M 840 158 L 840 180 L 818 180" fill="none" stroke="rgba(145,174,234,0.30)" strokeWidth="1.3" />
    <path d="M 80 184 L 62 184 L 62 168" fill="none" stroke="rgba(145,174,234,0.18)" strokeWidth="1.2" />
    <path d="M 780 16 L 798 16 L 798 32" fill="none" stroke="rgba(145,174,234,0.18)" strokeWidth="1.2" />
  </svg>

  <div style={{ display: 'flex', alignItems: 'center', gap: 12, position: 'relative', marginBottom: 18 }}>
    <svg width="70" height="1" viewBox="0 0 70 1"><rect width="70" height="1" fill="rgba(145,174,234,0.35)" /></svg>
    <div style={{ display: 'flex', fontSize: 11, fontWeight: 600, color: 'rgba(201,213,238,0.74)', letterSpacing: '4.5px', paddingLeft: 4.5 }}>{ 'STACK' }</div>
    <svg width="70" height="1" viewBox="0 0 70 1"><rect width="70" height="1" fill="rgba(145,174,234,0.35)" /></svg>
  </div>

  <div style={{ display: 'flex', gap: 10, marginBottom: 10, position: 'relative' }}>
    {[
      ['C++', '#8FAEE8'], ['C#', '#A99ADB'], ['HTML', '#C9D5EE'],
      ['JavaScript', '#B7C4E2'], ['CSS', '#7E9BD4'], ['Python', '#BFB2E2']
    ].map(function(p) {
      return (
        <div key={p[0]} style={{
          display: 'flex', alignItems: 'center', gap: 8, padding: '8px 17px', borderRadius: 20,
          background: 'rgba(145,174,234,0.06)', border: '1px solid rgba(145,174,234,0.22)',
          color: '#C9D5EE', fontSize: 12.5, fontWeight: 500, letterSpacing: '0.2px'
        }}>
          <div style={{ display: 'flex', width: 6, height: 6, borderRadius: 3, background: p[1] }} />
          <div style={{ display: 'flex' }}>{p[0]}</div>
        </div>
      );
    })}
  </div>

  <div style={{ display: 'flex', gap: 10, position: 'relative' }}>
    {[
      ['GitHub', '#DCE7FF'], ['GitHub Actions', '#DCE7FF'], ['Markdown', '#DCE7FF'], ['SVG', '#DCE7FF']
    ].map(function(p) {
      return (
        <div key={p[0]} style={{
          display: 'flex', alignItems: 'center', gap: 8, padding: '8px 17px', borderRadius: 20,
          background: 'rgba(145,174,234,0.06)', border: '1px solid rgba(145,174,234,0.22)',
          color: '#C9D5EE', fontSize: 12.5, fontWeight: 500, letterSpacing: '0.2px'
        }}>
          <div style={{ display: 'flex', width: 6, height: 6, borderRadius: 3, background: p[1] }} />
          <div style={{ display: 'flex' }}>{p[0]}</div>
        </div>
      );
    })}
  </div>
</div>
```

<p align="center"><sub>╭・ ─────────── ♡ ─────────── ・╮</sub></p>

```aura width=186 height=50 inline align=center link="https://github.com/heliynn"
<div style={{ width: '100%', height: '100%', position: 'relative', display: 'flex', fontFamily: 'Inter' }}>
  <div style={{ position: 'absolute', top: 5, left: 6, width: 174, height: 40, borderRadius: 20, background: 'rgba(12,21,41,0.92)', border: '1px solid rgba(145,174,234,0.26)', display: 'flex' }} />
  <div style={{ position: 'absolute', left: 82, top: 0, height: 50, display: 'flex', alignItems: 'center' }}>
    <div style={{ display: 'flex', fontSize: 13, fontWeight: 600, color: '#DCE7FF', letterSpacing: '0.4px' }}>{ 'GitHub' }</div>
  </div>
  <svg width="186" height="50" viewBox="0 0 186 50" style={{ position: 'absolute', top: 0, left: 0 }}>
    <g transform="translate(59 16.5) scale(0.7083)">
      <path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297c0-6.627-5.373-12-12-12" fill="#DCE7FF" />
    </g>
  </svg>
</div>
```

```aura width=236 height=50 inline align=center link="https://servyy.pages.dev/"
<div style={{ width: '100%', height: '100%', position: 'relative', display: 'flex', fontFamily: 'Inter' }}>
  <div style={{ position: 'absolute', top: 5, left: 6, width: 224, height: 40, borderRadius: 20, background: 'rgba(12,21,41,0.92)', border: '1px solid rgba(145,174,234,0.26)', display: 'flex' }} />
  <div style={{ position: 'absolute', left: 76, top: 0, height: 50, display: 'flex', alignItems: 'center' }}>
    <div style={{ display: 'flex', fontSize: 13, fontWeight: 600, color: '#DCE7FF', letterSpacing: '0.4px' }}>{ 'servyy.pages.dev' }</div>
  </div>
  <svg width="236" height="50" viewBox="0 0 236 50" style={{ position: 'absolute', top: 0, left: 0 }}>
    <g transform="translate(51 16.5) scale(0.7083)" fill="none">
      <circle cx="12" cy="12" r="9.2" stroke="#DCE7FF" strokeWidth="2.2" />
      <ellipse cx="12" cy="12" rx="4.2" ry="9.2" stroke="#DCE7FF" strokeWidth="1.8" />
      <line x1="3" y1="12" x2="21" y2="12" stroke="#DCE7FF" strokeWidth="1.8" />
    </g>
  </svg>
</div>
```

```aura width=172 height=50 inline align=center link="mailto:heliynn@proton.me"
<div style={{ width: '100%', height: '100%', position: 'relative', display: 'flex', fontFamily: 'Inter' }}>
  <div style={{ position: 'absolute', top: 5, left: 6, width: 160, height: 40, borderRadius: 20, background: 'rgba(12,21,41,0.92)', border: '1px solid rgba(145,174,234,0.26)', display: 'flex' }} />
  <div style={{ position: 'absolute', left: 81, top: 0, height: 50, display: 'flex', alignItems: 'center' }}>
    <div style={{ display: 'flex', fontSize: 13, fontWeight: 600, color: '#DCE7FF', letterSpacing: '0.4px' }}>{ 'Email' }</div>
  </div>
  <svg width="172" height="50" viewBox="0 0 172 50" style={{ position: 'absolute', top: 0, left: 0 }}>
    <g transform="translate(56 16.5) scale(0.7083)" fill="none">
      <rect x="2.7" y="5" width="18.6" height="14" rx="3" stroke="#DCE7FF" strokeWidth="2.2" />
      <path d="M4 7.2 L12 13.2 L20 7.2" stroke="#DCE7FF" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" />
    </g>
  </svg>
</div>
```

<p align="center"><sub>╰・ ─────────── ♡ ─────────── ・╯</sub></p>
