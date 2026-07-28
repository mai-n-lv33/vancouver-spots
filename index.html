import { useState, useEffect } from "react";

const CATEGORIES = [
  { id: "all", label: "すべて", emoji: "🗺️", color: "#64748b" },
  { id: "lake", label: "湖", emoji: "🏞️", color: "#0ea5e9" },
  { id: "beach", label: "ビーチ", emoji: "🌊", color: "#06b6d4" },
  { id: "hike", label: "ハイク", emoji: "🥾", color: "#16a34a" },
  { id: "park", label: "公園", emoji: "🌿", color: "#65a30d" },
  { id: "island", label: "アイランド", emoji: "🏝️", color: "#d97706" },
  { id: "other", label: "その他", emoji: "📍", color: "#9333ea" },
];

const INITIAL_SPOTS = [
  { id: 1, name: "Sasamat Lake", lat: 49.3222, lng: -122.8889, category: "lake", memo: "バンクーバー近郊で一番水温が高い湖。泳ぎやすい🏊", visited: true },
  { id: 2, name: "Barnet Marine Park", lat: 49.2904, lng: -122.9237, category: "park", memo: "Burnabyの穴場海岸公園。バーベキューや散歩に◎", visited: true },
  { id: 3, name: "Spanish Banks Beach", lat: 49.2765, lng: -123.2133, category: "beach", memo: "Kitsよりのんびりできる。夕日が綺麗🌅", visited: true },
  { id: 4, name: "Whytecliff Park", lat: 49.3731, lng: -123.2886, category: "park", memo: "夕日が絶景！アザラシに会えることも🦭", visited: true },
  { id: 5, name: "Porteau Cove", lat: 49.5594, lng: -123.2354, category: "park", memo: "Squamishへの途中。海と山のビューが最高🏔️", visited: false },
  { id: 6, name: "Cultus Lake", lat: 49.0503, lng: -121.9883, category: "lake", memo: "Fraser Valley。ウォータースポーツが盛ん🚤", visited: true },
  { id: 7, name: "Lindeman Lake", lat: 49.1151, lng: -121.4568, category: "hike", memo: "エメラルドグリーンの湖。往復3.5kmのハイク🌿", visited: false },
  { id: 8, name: "Joffre Lakes", lat: 50.3413, lng: -122.4762, category: "hike", memo: "BC随一のターコイズ湖✨ 要予約！", visited: true },
  { id: 9, name: "Seton Lake", lat: 50.6872, lng: -122.1058, category: "lake", memo: "Lillooet近く。別世界感あるロードトリップ向け🏔️", visited: false },
  { id: 10, name: "Okanagan Lake", lat: 49.8339, lng: -119.5236, category: "lake", memo: "Kelowna周辺。ワイナリーとビーチのコンボ🍷", visited: false },
  { id: 11, name: "Kentucky-Alleyne Park", lat: 49.9101, lng: -120.5642, category: "lake", memo: "Merritt近く。キャンプ＆カヤック。天の川が見える🌌", visited: false },
  { id: 12, name: "Salt Spring Island", lat: 48.7693, lng: -123.4501, category: "island", memo: "フェリーで行くのんびり島。マーケットとカフェが素敵☕", visited: true },
  { id: 13, name: "Pender Island", lat: 48.7867, lng: -123.2894, category: "island", memo: "静かな島。鹿がそこらじゅうにいる🦌 フェリーで", visited: false },
];

const getCatInfo = (id) => CATEGORIES.find(c => c.id === id) || CATEGORIES[CATEGORIES.length - 1];

const MapEmbed = ({ spots }) => {
  const markers = spots.map(s => {
    const cat = getCatInfo(s.category);
    return `L.marker([${s.lat},${s.lng}],{icon:L.divIcon({html:'<div style="background:${cat.color};width:32px;height:32px;border-radius:50% 50% 50% 0;transform:rotate(-45deg);display:flex;align-items:center;justify-content:center;border:2px solid white;box-shadow:0 2px 8px rgba(0,0,0,0.3)"><span style="transform:rotate(45deg);font-size:14px">${cat.emoji}</span></div>',iconSize:[32,32],iconAnchor:[16,32],popupAnchor:[0,-34],className:''})}).addTo(map).bindPopup('<b>${s.name.replace(/'/g, "\\'")}</b><br><small>${cat.emoji} ${cat.label}${s.visited ? ' ✓ 行った' : ' 未訪問'}</small><br><small style="color:#666">${(s.memo||'').replace(/'/g, "\\'")}</small>')`;
  }).join(';');

  const html = `<!DOCTYPE html><html><head><meta charset="utf-8"/><meta name="viewport" content="width=device-width,initial-scale=1"/><link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"/><script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"><\/script><style>body,html{margin:0;padding:0;height:100%}#map{height:100vh}</style></head><body><div id="map"></div><script>var map=L.map('map').setView([49.5,-121.8],7);L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{attribution:'© OpenStreetMap',maxZoom:18}).addTo(map);${markers}<\/script></body></html>`;

  return <iframe srcDoc={html} style={{ width: "100%", height: "100%", border: "none" }} title="map" />;
};

const Modal = ({ spot, onClose, onSave, onDelete }) => {
  const [form, setForm] = useState(
    spot || { name: "", lat: "", lng: "", category: "lake", memo: "", visited: false }
  );
  const isNew = !spot?.id;
  const set = k => v => setForm(f => ({ ...f, [k]: v }));

  const handleSave = () => {
    if (!form.name.trim()) return alert("スポット名を入力してください");
    const lat = parseFloat(form.lat);
    const lng = parseFloat(form.lng);
    if (isNaN(lat) || isNaN(lng)) return alert("緯度・経度を正しく入力してください");
    onSave({ ...form, lat, lng });
  };

  return (
    <div onClick={e => { if (e.target === e.currentTarget) onClose(); }} style={{ position:"fixed",inset:0,background:"rgba(0,0,0,0.5)",display:"flex",alignItems:"flex-end",justifyContent:"center",zIndex:1000,backdropFilter:"blur(4px)" }}>
      <div style={{ background:"white",borderRadius:"20px 20px 0 0",width:"100%",maxWidth:500,padding:"24px 20px 36px",maxHeight:"85vh",overflowY:"auto" }}>
        <div style={{ display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:20 }}>
          <h2 style={{ margin:0,fontSize:17,color:"#1a1a2e",fontWeight:700 }}>{isNew ? "📍 スポットを追加" : "✏️ スポットを編集"}</h2>
          <button onClick={onClose} style={{ background:"none",border:"none",fontSize:20,cursor:"pointer",color:"#999" }}>✕</button>
        </div>

        <p style={{ fontSize:11,color:"#9ca3af",letterSpacing:1,margin:"0 0 6px",fontWeight:600 }}>スポット名</p>
        <input value={form.name} onChange={e => set("name")(e.target.value)} placeholder="例: Garibaldi Lake" style={{ width:"100%",padding:"10px 12px",borderRadius:10,border:"1.5px solid #e5e7eb",fontSize:13,marginBottom:16,boxSizing:"border-box",fontFamily:"inherit",outline:"none" }} />

        <p style={{ fontSize:11,color:"#9ca3af",letterSpacing:1,margin:"0 0 6px",fontWeight:600 }}>カテゴリ</p>
        <div style={{ display:"flex",flexWrap:"wrap",gap:8,marginBottom:16 }}>
          {CATEGORIES.filter(c => c.id !== "all").map(c => (
            <button key={c.id} onClick={() => set("category")(c.id)} style={{ padding:"6px 12px",borderRadius:20,fontSize:12,cursor:"pointer",border:`2px solid ${form.category===c.id?c.color:"#e5e7eb"}`,background:form.category===c.id?c.color+"22":"white",color:form.category===c.id?c.color:"#666",fontWeight:form.category===c.id?700:400 }}>{c.emoji} {c.label}</button>
          ))}
        </div>

        <div style={{ display:"grid",gridTemplateColumns:"1fr 1fr",gap:12,marginBottom:16 }}>
          <div>
            <p style={{ fontSize:11,color:"#9ca3af",margin:"0 0 6px",fontWeight:600 }}>緯度 (lat)</p>
            <input value={form.lat} onChange={e => set("lat")(e.target.value)} placeholder="49.3222" style={{ width:"100%",padding:"10px 12px",borderRadius:10,border:"1.5px solid #e5e7eb",fontSize:13,boxSizing:"border-box",fontFamily:"inherit",outline:"none" }} />
          </div>
          <div>
            <p style={{ fontSize:11,color:"#9ca3af",margin:"0 0 6px",fontWeight:600 }}>経度 (lng)</p>
            <input value={form.lng} onChange={e => set("lng")(e.target.value)} placeholder="-122.8889" style={{ width:"100%",padding:"10px 12px",borderRadius:10,border:"1.5px solid #e5e7eb",fontSize:13,boxSizing:"border-box",fontFamily:"inherit",outline:"none" }} />
          </div>
        </div>

        <p style={{ fontSize:11,color:"#9ca3af",margin:"0 0 6px",fontWeight:600 }}>メモ</p>
        <textarea value={form.memo} onChange={e => set("memo")(e.target.value)} placeholder="おすすめポイント、注意点など" style={{ width:"100%",padding:"10px 12px",borderRadius:10,border:"1.5px solid #e5e7eb",fontSize:13,lineHeight:1.6,resize:"vertical",minHeight:80,fontFamily:"inherit",boxSizing:"border-box",outline:"none",marginBottom:16 }} />

        <div style={{ display:"flex",alignItems:"center",gap:10,marginBottom:20 }}>
          <button onClick={() => set("visited")(!form.visited)} style={{ width:44,height:24,borderRadius:12,border:"none",cursor:"pointer",background:form.visited?"#16a34a":"#d1d5db",position:"relative",transition:"background 0.2s" }}>
            <span style={{ position:"absolute",top:2,left:form.visited?22:2,width:20,height:20,borderRadius:"50%",background:"white",transition:"left 0.2s",display:"block" }} />
          </button>
          <span style={{ fontSize:13,color:form.visited?"#16a34a":"#9ca3af",fontWeight:600 }}>{form.visited ? "✓ 行ったことある" : "まだ行ってない"}</span>
        </div>

        <div style={{ display:"flex",gap:10 }}>
          {!isNew && <button onClick={() => { if(window.confirm("削除しますか？")) onDelete(form.id); }} style={{ padding:"12px 16px",borderRadius:10,border:"1.5px solid #fca5a5",background:"white",color:"#ef4444",fontSize:13,cursor:"pointer" }}>🗑️ 削除</button>}
          <button onClick={handleSave} style={{ flex:1,padding:"12px",borderRadius:10,border:"none",background:"linear-gradient(135deg,#16a34a,#0ea5e9)",color:"white",fontSize:14,fontWeight:700,cursor:"pointer" }}>{isNew ? "追加する" : "保存する"}</button>
        </div>
      </div>
    </div>
  );
};

export default function App() {
  const [spots, setSpots] = useState([]);
  const [activeCat, setActiveCat] = useState("all");
  const [modal, setModal] = useState(null);
  const [view, setView] = useState("map");
  const [search, setSearch] = useState("");

  useEffect(() => {
    try {
      const saved = localStorage.getItem("vancouver-spots");
      setSpots(saved ? JSON.parse(saved) : INITIAL_SPOTS);
    } catch { setSpots(INITIAL_SPOTS); }
  }, []);

  useEffect(() => {
    if (spots.length > 0) {
      try { localStorage.setItem("vancouver-spots", JSON.stringify(spots)); } catch {}
    }
  }, [spots]);

  const handleSave = (data) => {
    if (data.id) {
      setSpots(prev => prev.map(s => s.id === data.id ? data : s));
    } else {
      setSpots(prev => [...prev, { ...data, id: Date.now() }]);
    }
    setModal(null);
  };

  const handleDelete = (id) => {
    setSpots(prev => prev.filter(s => s.id !== id));
    setModal(null);
  };

  const filtered = spots.filter(s => {
    const matchCat = activeCat === "all" || s.category === activeCat;
    const matchSearch = s.name.toLowerCase().includes(search.toLowerCase()) || (s.memo||"").toLowerCase().includes(search.toLowerCase());
    return matchCat && matchSearch;
  });

  const visitedCount = spots.filter(s => s.visited).length;

  return (
    <div style={{ height:"100vh",display:"flex",flexDirection:"column",background:"#f8fafc",fontFamily:"'Hiragino Kaku Gothic ProN','Noto Sans JP',sans-serif" }}>
      {/* Header */}
      <div style={{ background:"white",borderBottom:"1px solid #e5e7eb",padding:"12px 16px 0",flexShrink:0,boxShadow:"0 1px 4px rgba(0,0,0,0.06)" }}>
        <div style={{ display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:10 }}>
          <div>
            <h1 style={{ margin:0,fontSize:16,fontWeight:800,color:"#1a1a2e" }}>🌲 Vancouver Spots</h1>
            <p style={{ margin:0,fontSize:11,color:"#9ca3af" }}>{visitedCount}/{spots.length} か所 訪問済み</p>
          </div>
          <div style={{ display:"flex",gap:8 }}>
            <div style={{ display:"flex",background:"#f3f4f6",borderRadius:8,padding:2 }}>
              {["map","list"].map(v => (
                <button key={v} onClick={() => setView(v)} style={{ padding:"5px 10px",borderRadius:6,border:"none",background:view===v?"white":"transparent",color:view===v?"#1a1a2e":"#9ca3af",fontSize:12,cursor:"pointer",fontWeight:view===v?700:400,boxShadow:view===v?"0 1px 3px rgba(0,0,0,0.1)":"none" }}>{v==="map"?"🗺️":"📋"}</button>
              ))}
            </div>
            <button onClick={() => setModal("add")} style={{ padding:"6px 12px",borderRadius:8,border:"none",background:"linear-gradient(135deg,#16a34a,#0ea5e9)",color:"white",fontSize:12,fontWeight:700,cursor:"pointer" }}>＋ 追加</button>
          </div>
        </div>
        <input value={search} onChange={e => setSearch(e.target.value)} placeholder="🔍 スポットを検索..." style={{ width:"100%",padding:"8px 12px",borderRadius:8,border:"1.5px solid #e5e7eb",fontSize:13,boxSizing:"border-box",outline:"none",marginBottom:10,fontFamily:"inherit" }} />
        <div style={{ display:"flex",gap:6,overflowX:"auto",paddingBottom:10,scrollbarWidth:"none" }}>
          {CATEGORIES.map(c => {
            const count = c.id==="all" ? spots.length : spots.filter(s=>s.category===c.id).length;
            return <button key={c.id} onClick={() => setActiveCat(c.id)} style={{ flexShrink:0,padding:"5px 10px",borderRadius:20,border:"1.5px solid",borderColor:activeCat===c.id?c.color:"#e5e7eb",background:activeCat===c.id?c.color+"18":"white",color:activeCat===c.id?c.color:"#6b7280",fontSize:11,cursor:"pointer",fontWeight:activeCat===c.id?700:400,whiteSpace:"nowrap" }}>{c.emoji} {c.label} <span style={{ opacity:0.6 }}>{count}</span></button>;
          })}
        </div>
      </div>

      {/* Content */}
      <div style={{ flex:1,overflow:"hidden" }}>
        {view==="map" ? (
          <MapEmbed spots={filtered} />
        ) : (
          <div style={{ height:"100%",overflowY:"auto",padding:"12px 16px" }}>
            {filtered.length===0 ? (
              <div style={{ textAlign:"center",padding:"48px 0",color:"#9ca3af" }}>
                <div style={{ fontSize:32,marginBottom:8 }}>🗺️</div>
                <p style={{ fontSize:13 }}>スポットがありません</p>
                <button onClick={() => setModal("add")} style={{ marginTop:12,padding:"10px 20px",borderRadius:8,border:"none",background:"#16a34a",color:"white",fontSize:13,cursor:"pointer" }}>＋ 追加する</button>
              </div>
            ) : filtered.map(s => {
              const cat = getCatInfo(s.category);
              return (
                <div key={s.id} onClick={() => setModal(s)} style={{ background:"white",borderRadius:12,padding:"14px 16px",marginBottom:10,border:"1.5px solid #f0f0f0",cursor:"pointer",boxShadow:"0 1px 4px rgba(0,0,0,0.05)" }}>
                  <div style={{ display:"flex",justifyContent:"space-between",alignItems:"flex-start" }}>
                    <div style={{ flex:1 }}>
                      <div style={{ display:"flex",alignItems:"center",gap:8,marginBottom:4 }}>
                        <span style={{ fontSize:18 }}>{cat.emoji}</span>
                        <span style={{ fontSize:15,fontWeight:700,color:"#1a1a2e" }}>{s.name}</span>
                      </div>
                      {s.memo && <p style={{ fontSize:12,color:"#6b7280",margin:0,lineHeight:1.5 }}>{s.memo}</p>}
                      <div style={{ display:"flex",gap:6,marginTop:8 }}>
                        <span style={{ fontSize:10,padding:"2px 8px",borderRadius:10,background:cat.color+"18",color:cat.color,fontWeight:600 }}>{cat.label}</span>
                        <span style={{ fontSize:10,padding:"2px 8px",borderRadius:10,background:s.visited?"#dcfce7":"#f3f4f6",color:s.visited?"#16a34a":"#9ca3af",fontWeight:600 }}>{s.visited?"✓ 行った":"未訪問"}</span>
                      </div>
                    </div>
                    <span style={{ color:"#d1d5db",fontSize:16,marginLeft:8 }}>›</span>
                  </div>
                </div>
              );
            })}
          </div>
        )}
      </div>

      {modal && <Modal spot={modal==="add"?null:modal} onClose={() => setModal(null)} onSave={handleSave} onDelete={handleDelete} />}
    </div>
  );
}
