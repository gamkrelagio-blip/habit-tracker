<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
  <title>Habit Tracker</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.production.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.2/babel.min.js"></script>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { background: #0a0a0a; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; }
    button { font-family: inherit; }
    input  { font-family: inherit; }
    ::-webkit-scrollbar { width: 4px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.15); border-radius: 2px; }
  </style>
</head>
<body>
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect, useRef } = React;

    const P = {
      black: "#000000", white: "#ffffff", purple: "#9157ff",
      teal: "#20d1d1", green: "#0eec7d", red: "#e6476a", amber: "#ffb62e",
      bg: "#0a0a0a", surface: "#141414", surface2: "#1e1e1e",
      border: "rgba(255,255,255,0.08)", border2: "rgba(255,255,255,0.15)",
      muted: "rgba(255,255,255,0.45)", sub: "rgba(255,255,255,0.65)",
    };

    const CATEGORIES = [
      { name: "Health",      color: P.green,  bg: "rgba(14,236,125,0.12)",  text: P.green },
      { name: "Work",        color: P.teal,   bg: "rgba(32,209,209,0.12)",  text: P.teal },
      { name: "Mindfulness", color: P.purple, bg: "rgba(145,87,255,0.12)",  text: P.purple },
      { name: "Fitness",     color: P.amber,  bg: "rgba(255,182,46,0.12)",  text: P.amber },
      { name: "Learning",    color: P.teal,   bg: "rgba(32,209,209,0.12)",  text: P.teal },
      { name: "Social",      color: P.red,    bg: "rgba(230,71,106,0.12)",  text: P.red },
    ];

    const today   = () => new Date().toISOString().slice(0, 10);
    const dayKey  = d => d.toISOString().slice(0, 10);
    const last7   = () => Array.from({ length: 7 }, (_, i) => {
      const d = new Date(); d.setDate(d.getDate() - 6 + i); return dayKey(d);
    });

    const DEFAULT_HABITS = [
      { id: "h1", name: "Morning meditation", category: "Mindfulness", createdAt: today() },
      { id: "h2", name: "30 min exercise",    category: "Fitness",     createdAt: today() },
      { id: "h3", name: "Read 20 pages",      category: "Learning",    createdAt: today() },
    ];

    // localStorage instead of window.storage
    function useStorage(key, fallback) {
      const stored = (() => { try { const v = localStorage.getItem(key); return v ? JSON.parse(v) : null; } catch { return null; } })();
      const [val, setVal] = useState(stored ?? fallback);
      const save = v => {
        setVal(v);
        try { localStorage.setItem(key, JSON.stringify(v)); } catch {}
      };
      return [val, save, true];
    }

    function streakFor(id, logs) {
      let s = 0, d = new Date();
      while (true) { if (logs[dayKey(d)]?.[id]) { s++; d.setDate(d.getDate()-1); } else break; }
      return s;
    }
    function rate7(id, logs) {
      return Math.round(last7().filter(d => logs[d]?.[id]).length / 7 * 100);
    }

    const cat = name => CATEGORIES.find(c => c.name === name) || CATEGORIES[0];

    const inputStyle = {
      width: "100%", boxSizing: "border-box", padding: "9px 12px",
      background: P.surface2, border: `1px solid ${P.border2}`, borderRadius: 8,
      color: P.white, fontSize: 14, outline: "none",
    };

    function App() {
      const [habits, setHabits, hl] = useStorage("habits_v2", DEFAULT_HABITS);
      const [logs,   setLogs,   ll] = useStorage("logs_v2",   {});
      const [view, setView]         = useState("today");
      const [showAdd, setShowAdd]   = useState(false);
      const [form, setForm]         = useState({ name: "", category: "Health" });
      const [aiOpen, setAiOpen]     = useState(false);
      const [apiKey, setApiKey]     = useState(() => { try { return localStorage.getItem("hb_apikey") || ""; } catch { return ""; } });
      const [aiMsgs, setAiMsgs]     = useState([{ role: "assistant", content: "Hey! I'm your habit coach. Ask me how you're doing, or for tips to stay consistent." }]);
      const [aiInput, setAiInput]   = useState("");
      const [aiLoading, setAiLoading] = useState(false);
      const [showKeyInput, setShowKeyInput] = useState(false);
      const aiRef = useRef(null);

      const todayKey  = today();
      const todayLogs = logs[todayKey] || {};
      const todayDone = habits.filter(h => todayLogs[h.id]).length;
      const todayPct  = habits.length ? Math.round(todayDone / habits.length * 100) : 0;

      const toggle = id => setLogs({ ...logs, [todayKey]: { ...todayLogs, [id]: !todayLogs[id] } });

      const addHabit = () => {
        if (!form.name.trim()) return;
        setHabits([...habits, { id: "h" + Date.now(), name: form.name.trim(), category: form.category, createdAt: today() }]);
        setForm({ name: "", category: "Health" });
        setShowAdd(false);
      };

      const removeHabit = id => setHabits(habits.filter(h => h.id !== id));

      const saveApiKey = key => {
        setApiKey(key);
        try { localStorage.setItem("hb_apikey", key); } catch {}
      };

      const sendAI = async () => {
        if (!aiInput.trim() || aiLoading) return;
        if (!apiKey) { setShowKeyInput(true); return; }
        const userMsg = aiInput.trim(); setAiInput("");
        const newMsgs = [...aiMsgs, { role: "user", content: userMsg }];
        setAiMsgs(newMsgs); setAiLoading(true);
        const stats = habits.map(h => `- ${h.name} (${h.category}): ${rate7(h.id, logs)}% last 7 days, streak: ${streakFor(h.id, logs)}d`).join("\n");
        try {
          const res = await fetch("https://api.anthropic.com/v1/messages", {
            method: "POST",
            headers: { "Content-Type": "application/json", "x-api-key": apiKey, "anthropic-version": "2023-06-01", "anthropic-dangerous-direct-browser-access": "true" },
            body: JSON.stringify({
              model: "claude-sonnet-4-20250514", max_tokens: 200,
              system: `You are a concise, motivating habit coach. User data:\nToday: ${todayDone}/${habits.length} (${todayPct}%)\n${stats}\nKeep replies under 100 words.`,
              messages: newMsgs.map(m => ({ role: m.role, content: m.content }))
            })
          });
          const data = await res.json();
          setAiMsgs([...newMsgs, { role: "assistant", content: data.content?.[0]?.text || "Try again shortly." }]);
        } catch { setAiMsgs([...newMsgs, { role: "assistant", content: "Connection error." }]); }
        setAiLoading(false);
        setTimeout(() => aiRef.current?.scrollTo({ top: 99999, behavior: "smooth" }), 80);
      };

      const days = last7();
      const dayLabels = ["Su","Mo","Tu","We","Th","Fr","Sa"];

      return (
        <div style={{ background: P.bg, minHeight: "100vh", color: P.white }}>
          <div style={{ maxWidth: 500, margin: "0 auto", padding: "1.5rem 1rem 5rem" }}>

            {/* Header */}
            <div style={{ display: "flex", alignItems: "flex-start", justifyContent: "space-between", marginBottom: "1.5rem" }}>
              <div>
                <h2 style={{ margin: 0, fontSize: 22, fontWeight: 500, color: P.white }}>My habits</h2>
                <p style={{ margin: "2px 0 0", fontSize: 13, color: P.muted }}>
                  {new Date().toLocaleDateString("en-US", { weekday: "long", month: "long", day: "numeric" })}
                </p>
              </div>
              <button onClick={() => setAiOpen(!aiOpen)} style={{ fontSize: 12, padding: "6px 14px", borderRadius: 8, border: `1px solid ${aiOpen ? P.purple : P.border2}`, background: aiOpen ? "rgba(145,87,255,0.15)" : "transparent", cursor: "pointer", color: aiOpen ? P.purple : P.sub, fontWeight: 500 }}>
                AI coach
              </button>
            </div>

            {/* AI Chat */}
            {aiOpen && (
              <div style={{ border: `1px solid ${P.border2}`, borderRadius: 12, marginBottom: "1.25rem", overflow: "hidden", background: P.surface }}>
                <div style={{ padding: "6px 12px", borderBottom: `1px solid ${P.border}`, display: "flex", alignItems: "center", justifyContent: "space-between" }}>
                  <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
                    <div style={{ width: 8, height: 8, borderRadius: "50%", background: P.purple }} />
                    <span style={{ fontSize: 12, color: P.sub, fontWeight: 500 }}>Habit coach</span>
                  </div>
                  <button onClick={() => setShowKeyInput(!showKeyInput)} style={{ fontSize: 11, padding: "3px 8px", borderRadius: 5, border: `1px solid ${P.border}`, background: "transparent", cursor: "pointer", color: apiKey ? P.green : P.amber }}>
                    {apiKey ? "✓ API key set" : "Set API key"}
                  </button>
                </div>

                {showKeyInput && (
                  <div style={{ padding: "10px 12px", borderBottom: `1px solid ${P.border}`, background: P.surface2 }}>
                    <p style={{ fontSize: 11, color: P.muted, marginBottom: 6 }}>Enter your Anthropic API key to use AI coach:</p>
                    <div style={{ display: "flex", gap: 6 }}>
                      <input
                        type="password"
                        placeholder="sk-ant-..."
                        defaultValue={apiKey}
                        onChange={e => saveApiKey(e.target.value)}
                        style={{ ...inputStyle, fontSize: 12, padding: "6px 10px" }}
                      />
                      <button onClick={() => setShowKeyInput(false)} style={{ padding: "6px 10px", fontSize: 11, borderRadius: 6, border: `1px solid ${P.purple}`, background: "rgba(145,87,255,0.15)", cursor: "pointer", color: P.purple }}>OK</button>
                    </div>
                    <p style={{ fontSize: 10, color: P.muted, marginTop: 5 }}>Key is saved locally on your device only.</p>
                  </div>
                )}

                <div ref={aiRef} style={{ maxHeight: 200, overflowY: "auto", padding: "12px", display: "flex", flexDirection: "column", gap: 8 }}>
                  {aiMsgs.map((m, i) => (
                    <div key={i} style={{ display: "flex", justifyContent: m.role === "user" ? "flex-end" : "flex-start" }}>
                      <div style={{ maxWidth: "82%", fontSize: 13, lineHeight: 1.6, padding: "8px 12px", borderRadius: 10, background: m.role === "user" ? "rgba(145,87,255,0.2)" : P.surface2, color: m.role === "user" ? P.purple : P.sub, border: `1px solid ${m.role === "user" ? "rgba(145,87,255,0.3)" : P.border}` }}>
                        {m.content}
                      </div>
                    </div>
                  ))}
                  {aiLoading && <div style={{ fontSize: 12, color: P.muted }}>Thinking…</div>}
                </div>
                <div style={{ display: "flex", borderTop: `1px solid ${P.border}`, padding: "8px 10px", gap: 8 }}>
                  <input value={aiInput} onChange={e => setAiInput(e.target.value)} onKeyDown={e => e.key === "Enter" && sendAI()} placeholder={apiKey ? "Ask your coach…" : "Set API key first →"} style={{ flex: 1, fontSize: 13, border: "none", outline: "none", background: "transparent", color: P.white }} />
                  <button onClick={sendAI} style={{ fontSize: 12, padding: "4px 12px", borderRadius: 6, border: `1px solid ${P.border2}`, background: "transparent", cursor: "pointer", color: P.sub }}>Send</button>
                </div>
              </div>
            )}

            {/* Nav */}
            <div style={{ display: "flex", gap: 4, marginBottom: "1.25rem", background: P.surface, borderRadius: 10, padding: 4, border: `1px solid ${P.border}` }}>
              {["today","progress","all"].map(v => (
                <button key={v} onClick={() => setView(v)} style={{ flex: 1, padding: "7px 0", fontSize: 13, border: "none", borderRadius: 7, background: view === v ? P.surface2 : "transparent", fontWeight: view === v ? 500 : 400, cursor: "pointer", color: view === v ? P.white : P.muted, boxShadow: view === v ? `0 0 0 1px ${P.border2}` : "none" }}>
                  {v.charAt(0).toUpperCase() + v.slice(1)}
                </button>
              ))}
            </div>

            {/* TODAY */}
            {view === "today" && (
              <div>
                <div style={{ display: "flex", alignItems: "center", gap: 16, background: P.surface, borderRadius: 12, padding: "14px 16px", marginBottom: "1rem", border: `1px solid ${P.border}` }}>
                  <svg width="54" height="54" viewBox="0 0 54 54">
                    <circle cx="27" cy="27" r="21" fill="none" stroke={P.surface2} strokeWidth="5" />
                    <circle cx="27" cy="27" r="21" fill="none" stroke={P.green} strokeWidth="5"
                      strokeDasharray={`${2 * Math.PI * 21}`}
                      strokeDashoffset={`${2 * Math.PI * 21 * (1 - todayPct / 100)}`}
                      strokeLinecap="round" transform="rotate(-90 27 27)" />
                    <text x="27" y="32" textAnchor="middle" fontSize="12" fontWeight="500" fill={P.white}>{todayPct}%</text>
                  </svg>
                  <div>
                    <p style={{ margin: 0, fontWeight: 500, fontSize: 15, color: P.white }}>{todayDone} of {habits.length} done</p>
                    <p style={{ margin: "2px 0 0", fontSize: 13, color: P.muted }}>
                      {todayPct === 100 ? "Perfect day!" : todayPct >= 50 ? "Great progress, keep going!" : "Let's get started!"}
                    </p>
                  </div>
                  <div style={{ marginLeft: "auto", textAlign: "right" }}>
                    <p style={{ margin: 0, fontSize: 11, color: P.muted }}>Best streak</p>
                    <p style={{ margin: 0, fontSize: 18, fontWeight: 500, color: P.amber }}>{Math.max(0, ...habits.map(h => streakFor(h.id, logs)))}d</p>
                  </div>
                </div>

                {habits.map(h => {
                  const done = !!todayLogs[h.id];
                  const streak = streakFor(h.id, logs);
                  const c = cat(h.category);
                  return (
                    <div key={h.id} onClick={() => toggle(h.id)} style={{ display: "flex", alignItems: "center", gap: 12, padding: "13px 14px", marginBottom: 8, borderRadius: 12, border: `1px solid ${done ? c.color + "44" : P.border}`, background: done ? c.bg : P.surface, cursor: "pointer" }}>
                      <div style={{ width: 24, height: 24, borderRadius: "50%", border: done ? "none" : `1.5px solid ${P.border2}`, background: done ? c.color : "transparent", display: "flex", alignItems: "center", justifyContent: "center", flexShrink: 0 }}>
                        {done && <svg width="12" height="12" viewBox="0 0 12 12"><polyline points="2,6 5,9 10,3" fill="none" stroke={P.black} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"/></svg>}
                      </div>
                      <div style={{ flex: 1 }}>
                        <p style={{ margin: 0, fontSize: 14, fontWeight: 500, color: done ? c.text : P.white, textDecoration: done ? "line-through" : "none" }}>{h.name}</p>
                        <span style={{ fontSize: 11, padding: "2px 8px", borderRadius: 20, background: c.bg, color: c.text, border: `1px solid ${c.color}22` }}>{h.category}</span>
                      </div>
                      {streak > 0 && (
                        <div style={{ display: "flex", alignItems: "center", gap: 4 }}>
                          <div style={{ width: 6, height: 6, borderRadius: "50%", background: P.amber }} />
                          <span style={{ fontSize: 12, color: P.amber, fontWeight: 500 }}>{streak}d</span>
                        </div>
                      )}
                    </div>
                  );
                })}

                <button onClick={() => setShowAdd(!showAdd)} style={{ width: "100%", marginTop: 4, padding: "11px", fontSize: 13, borderRadius: 12, border: `1px dashed ${P.border2}`, background: "transparent", cursor: "pointer", color: P.muted }}>
                  + Add habit
                </button>

                {showAdd && (
                  <div style={{ marginTop: 10, padding: "14px 16px", borderRadius: 12, border: `1px solid ${P.border2}`, background: P.surface }}>
                    <input value={form.name} onChange={e => setForm({ ...form, name: e.target.value })} onKeyDown={e => e.key === "Enter" && addHabit()} placeholder="Habit name…" style={{ ...inputStyle, marginBottom: 12 }} />
                    <div style={{ display: "flex", flexWrap: "wrap", gap: 6, marginBottom: 12 }}>
                      {CATEGORIES.map(c => (
                        <button key={c.name} onClick={() => setForm({ ...form, category: c.name })} style={{ fontSize: 12, padding: "4px 11px", borderRadius: 20, border: `1px solid ${form.category === c.name ? c.color : P.border}`, background: form.category === c.name ? c.bg : "transparent", color: form.category === c.name ? c.text : P.muted, cursor: "pointer" }}>{c.name}</button>
                      ))}
                    </div>
                    <div style={{ display: "flex", gap: 8 }}>
                      <button onClick={addHabit} style={{ flex: 1, padding: "9px", fontSize: 13, borderRadius: 8, border: `1px solid ${P.purple}`, background: "rgba(145,87,255,0.15)", cursor: "pointer", color: P.purple, fontWeight: 500 }}>Save habit</button>
                      <button onClick={() => setShowAdd(false)} style={{ padding: "9px 14px", fontSize: 13, borderRadius: 8, border: `1px solid ${P.border}`, background: "transparent", cursor: "pointer", color: P.muted }}>Cancel</button>
                    </div>
                  </div>
                )}
              </div>
            )}

            {/* PROGRESS */}
            {view === "progress" && (
              <div>
                <p style={{ fontSize: 13, color: P.muted, marginTop: 0 }}>Last 7 days</p>
                {habits.map(h => {
                  const r = rate7(h.id, logs);
                  const streak = streakFor(h.id, logs);
                  const c = cat(h.category);
                  return (
                    <div key={h.id} style={{ marginBottom: 12, padding: "14px", borderRadius: 12, border: `1px solid ${P.border}`, background: P.surface }}>
                      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 10 }}>
                        <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
                          <div style={{ width: 8, height: 8, borderRadius: "50%", background: c.color }} />
                          <span style={{ fontSize: 14, fontWeight: 500, color: P.white }}>{h.name}</span>
                          <span style={{ fontSize: 11, padding: "2px 8px", borderRadius: 20, background: c.bg, color: c.text }}>{h.category}</span>
                        </div>
                        <span style={{ fontSize: 12, color: P.amber, fontWeight: 500 }}>{streak > 0 ? `${streak}d` : "—"}</span>
                      </div>
                      <div style={{ display: "flex", gap: 5, marginBottom: 10 }}>
                        {days.map(d => {
                          const done = logs[d]?.[h.id];
                          const dow = new Date(d + "T12:00:00").getDay();
                          return (
                            <div key={d} style={{ flex: 1, textAlign: "center" }}>
                              <div style={{ width: "100%", aspectRatio: "1", borderRadius: 5, background: done ? c.color : P.surface2, border: `1px solid ${done ? c.color : P.border}`, marginBottom: 4 }} />
                              <span style={{ fontSize: 10, color: P.muted }}>{dayLabels[dow]}</span>
                            </div>
                          );
                        })}
                      </div>
                      <div style={{ height: 3, background: P.surface2, borderRadius: 2, overflow: "hidden" }}>
                        <div style={{ height: "100%", width: `${r}%`, background: c.color, borderRadius: 2 }} />
                      </div>
                      <p style={{ margin: "6px 0 0", fontSize: 12, color: P.muted }}>{r}% completion</p>
                    </div>
                  );
                })}
              </div>
            )}

            {/* ALL */}
            {view === "all" && (
              <div>
                <p style={{ fontSize: 13, color: P.muted, marginTop: 0 }}>{habits.length} habit{habits.length !== 1 ? "s" : ""} tracked</p>
                {habits.map(h => {
                  const c = cat(h.category);
                  return (
                    <div key={h.id} style={{ display: "flex", alignItems: "center", gap: 12, padding: "12px 14px", marginBottom: 8, borderRadius: 12, border: `1px solid ${P.border}`, background: P.surface }}>
                      <div style={{ width: 10, height: 10, borderRadius: "50%", background: c.color, flexShrink: 0 }} />
                      <div style={{ flex: 1 }}>
                        <p style={{ margin: 0, fontSize: 14, fontWeight: 500, color: P.white }}>{h.name}</p>
                        <p style={{ margin: "2px 0 0", fontSize: 12, color: P.muted }}>{h.category} · {rate7(h.id, logs)}% this week · {streakFor(h.id, logs)}d streak</p>
                      </div>
                      <button onClick={() => removeHabit(h.id)} style={{ padding: "4px 10px", fontSize: 12, borderRadius: 6, border: `1px solid ${P.border}`, background: "transparent", cursor: "pointer", color: P.red }}>Remove</button>
                    </div>
                  );
                })}
                <button onClick={() => { setShowAdd(true); setView("today"); }} style={{ width: "100%", marginTop: 4, padding: "11px", fontSize: 13, borderRadius: 12, border: `1px dashed ${P.border2}`, background: "transparent", cursor: "pointer", color: P.muted }}>
                  + Add new habit
                </button>
              </div>
            )}
          </div>
        </div>
      );
    }

    const root = ReactDOM.createRoot(document.getElementById("root"));
    root.render(<App />);
  </script>
</body>
</html>
