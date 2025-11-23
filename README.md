import React, { useState, useEffect } from "react";
import { motion } from "framer-motion";
import { FiPlus } from "react-icons/fi";

const SCENTS = [
  "Warm fabric softener",
  "Rain on terrace",
  "Petrichor",
  "Jasmine breeze",
  "Lavender",
  "Sea salt",
  "Vanilla warmth",
  "Candle smoke",
];

const SAMPLE_SONGS = [
  "Illicit Affairs – Taylor Swift",
  "Until I Found You – Stephen Sanchez",
  "Snow On The Beach – Taylor Swift ft. Lana Del Rey",
  "Sunflower – Rex Orange County",
  "August – Taylor Swift",
];

function genPaletteFromSeed(seed) {
  let h = 0;
  for (let i = 0; i < seed.length; i++) h = (h * 31 + seed.charCodeAt(i)) % 360;
  return {
    base: `hsl(${h} 60% 45%)`,
    accent: `hsl(${(h + 30) % 360} 70% 63%)`,
    soft: `hsl(${(h + 200) % 360} 40% 92%)`,
    dark: `hsl(${(h + 180) % 360} 30% 12%)`,
  };
}

function summarizeMood(song, scent, text) {
  const lower = `${song} ${scent} ${text}`.toLowerCase();
  if (lower.includes("rain") || lower.includes("petrichor")) return "dreamy";
  if (lower.includes("sun") || lower.includes("sunlight") || lower.includes("sunflower")) return "warm";
  if (lower.includes("lavender") || lower.includes("calm")) return "calm";
  if (lower.includes("ache") || lower.includes("longing") || lower.includes("illicit")) return "aching";
  return "gentle";
}

export default function App() {
  const [username, setUsername] = useState("");
  const [signedIn, setSignedIn] = useState(false);
  const [error, setError] = useState("");

  const [song, setSong] = useState(SAMPLE_SONGS[0]);
  const [scent, setScent] = useState(SCENTS[0]);
  const [text, setText] = useState("");
  const [memories, setMemories] = useState([]);
  const [gallery, setGallery] = useState([]);
  const [showCreate, setShowCreate] = useState(true);
  const [filter, setFilter] = useState("");

  useEffect(() => {
    const m = localStorage.getItem("ssms:memories");
    const g = localStorage.getItem("ssms:gallery");
    if (m) setMemories(JSON.parse(m));
    if (g) setGallery(JSON.parse(g));
  }, []);

  useEffect(() => { localStorage.setItem("ssms:memories", JSON.stringify(memories)); }, [memories]);
  useEffect(() => { localStorage.setItem("ssms:gallery", JSON.stringify(gallery)); }, [gallery]);

  const handleSignIn = () => {
    setError("");
    if (!username.trim()) { setError("Please enter a username."); return; }
    setSignedIn(true);
  };

  const handleSaveMemory = (shared = false) => {
    if (!text.trim()) return;
    const palette = genPaletteFromSeed(song + scent + text);
    const mood = summarizeMood(song, scent, text);
    const entry = { id: Date.now().toString(36), song, scent, text, date: new Date().toISOString(), palette, mood };
    setMemories((m) => [entry, ...m]); setText("");
    if (shared) setGallery((g) => [{ ...entry, id: "g" + entry.id }, ...g]);
  };

  const starArray = Array.from({ length: 40 });
  const Stars = () => (
    <div className="absolute inset-0 pointer-events-none overflow-hidden z-0">
      {starArray.map((_, i) => (
        <motion.div key={i} initial={{ opacity: 0 }} animate={{ opacity: Math.random() * 0.6 + 0.2 }}
          transition={{ duration: 2, repeat: Infinity, repeatType: "reverse" }}
          className="absolute w-1 h-1 bg-black rounded-full"
          style={{ top: `${Math.random()*100}%`, left: `${Math.random()*100}%`, boxShadow:"0 0 4px rgba(0,0,0,0.8)" }} />
      ))}
    </div>
  );

  if (!signedIn) {
    return (
      <div className="relative w-full min-h-screen flex items-center justify-center bg-gradient-to-b from-rose-200 to-rose-400 text-white font-serif">
        <Stars />
        <div className="z-10 w-full max-w-md p-10 rounded-3xl shadow-2xl bg-white/10 backdrop-blur-xl border border-white/20 text-center">
          <h1 className="text-5xl mb-8 font-bold drop-shadow-xl">Scent Sonic</h1>
          <input type="text" placeholder="Username" value={username} onChange={(e)=>setUsername(e.target.value)}
            className="w-full mb-6 p-4 rounded-xl text-black" />
          <motion.button whileHover={{ scale:1.07 }} whileTap={{ scale:0.93 }} onClick={handleSignIn}
            className="w-full p-4 bg-white text-black rounded-xl shadow-md font-semibold">Enter</motion.button>
          {error && <p className="mt-3 text-red-200 text-sm">{error}</p>}
        </div>
      </div>
    );
  }

  const filteredGallery = filter ? gallery.filter((g)=>g.mood.toLowerCase().includes(filter.toLowerCase())) : gallery;

  return (
    <div className="relative min-h-screen bg-gradient-to-b from-rose-50 via-amber-50 to-slate-50 p-6 font-sans text-slate-900">
      <Stars />
      <div className="relative z-10 max-w-5xl mx-auto">
        <header className="flex items-center justify-between mb-6">
          <div><h1 className="text-3xl font-serif tracking-tight">Welcome, {username}</h1>
            <p className="text-sm text-slate-600 mt-1">Your scent × song memories live here.</p></div>
          <button className="px-4 py-2 rounded-full bg-white/70 shadow-sm" onClick={()=>setShowCreate((s)=>!s)}><FiPlus /></button>
        </header>

        {showCreate && (
          <div className="bg-white/60 backdrop-blur-sm rounded-2xl p-6 shadow-lg mb-6">
            <div className="grid md:grid-cols-3 gap-4">
              <div className="col-span-2">
                <label className="block text-xs text-slate-600 mb-2">Song</label>
                <input value={song} onChange={(e)=>setSong(e.target.value)} list="songs"
                  className="w-full rounded-xl p-3 bg-white outline-none shadow-inner text-sm"
                  placeholder="Search or paste a song name"/>
                <datalist id="songs">{SAMPLE_SONGS.map(s=><option key={s} value={s} />)}</datalist>

                <label className="block text-xs text-slate-600 mt-4 mb-2">Scent</label>
                <div className="flex flex-wrap gap-2">{SCENTS.map(s=>
                  <button key={s} onClick={()=>setScent(s)}
                    className={`px-3 py-1 rounded-full text-sm border ${scent===s?'bg-white/80':'bg-white/50'}`}>{s}</button>)}
                  <button className="px-3 py-1 rounded-full text-sm border bg-white/50" onClick={()=>setScent('Custom scent')}>+ Custom</button>
                </div>
              </div>
            </div>

            <div className="mt-4">
              <label className="text-xs text-slate-600 mb-2 block">Memory</label>
              <textarea value={text} onChange={(e)=>setText(e.target.value)} rows={4}
                placeholder='e.g. "Late October rain, terrace breeze..."'
                className="w-full rounded-2xl p-4 bg-white/70 outline-none text-sm shadow-inner"/>
              <div className="flex gap-3 mt-3">
                <button className="px-4 py-2 rounded-full bg-rose-600 text-white text-sm" onClick={()=>handleSaveMemory(false)}>Save</button>
                <button className="px-4 py-2 rounded-full bg-amber-100 text-sm" onClick={()=>handleSaveMemory(true)}>Share anonymously</button>
              </div>
            </div>
          </div>
        )}

        <section className="grid md:grid-cols-3 gap-4 mb-8">
          {memories.map(m=>(
            <div key={m.id} className="rounded-2xl overflow-hidden shadow-md bg-white/60 backdrop-blur-sm p-4">
              <div className="flex items-start justify-between gap-3">
                <div><h3 className="font-serif text-lg">{m.song}</h3>
                  <p className="text-xs text-slate-500">{m.scent} — {new Date(m.date).toLocaleString()}</p>
                </div>
              </div>
              <div className="mt-3 text-sm text-slate-700">{m.text}</div>
            </div>
          ))}
        </section>

        <section className="mb-12">
          <h2 className="font-serif text-2xl mb-4">Discover (Anonymous)</h2>
          <div className="grid md:grid-cols-3 gap-4">
            {filteredGallery.map(g=>
              <div key={g.id} className="rounded-2xl p-4 bg-white/60 backdrop-blur-sm shadow-sm">
                <div className="text-xs text-slate-500">{new Date(g.date).toLocaleDateString()}</div>
                <div className="font-medium mt-2">{g.song}</div>
                <div className="text-sm text-slate-600 mt-1">{g.scent}</div>
                <div className="mt-3 text-sm text-slate-700">{g.text.slice(0,140)}{g.text.length>140?'...':''}</div>
              </div>
            )}
          </div>
        </section>
      </div>

      <div className="fixed bottom-4 right-4 flex items-center gap-2 text-xs text-white/80 z-50">
        <span>MADE BY ANUSHKA</span>
        <img src="/lily-jump.png" alt="lily" className="w-6 h-6 animate-bounce" />
      </div>
    </div>
  );
}
