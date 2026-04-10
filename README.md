import { useState, useEffect, useCallback } from "react";

const WINE_TYPES = [
  { key: "red", label: "Red", color: "#722F37" },
  { key: "white", label: "White", color: "#E8D44D" },
  { key: "rosé", label: "Rosé", color: "#E8909C" },
  { key: "orange", label: "Orange", color: "#D4874E" },
];
const typeColor = (t) => WINE_TYPES.find((w) => w.key === t)?.color || "#722F37";
const typeLabel = (t) => WINE_TYPES.find((w) => w.key === t)?.label || "Red";

const FIELDS = [
  { key: "name", label: "Wine Name", required: true },
  { key: "grape", label: "Grape Variety" },
  { key: "region", label: "Region" },
  { key: "year", label: "Year", type: "number" },
  { key: "taste", label: "Taste Notes", multiline: true },
  { key: "soil", label: "Soil Type" },
  { key: "pairing", label: "Food Pairing", multiline: true },
  { key: "wineType", label: "Wine Type", type: "wineType" },
];
const DETAIL_FIELDS = FIELDS.filter((f) => f.key !== "name");

const EMPTY = { name: "", grape: "", region: "", year: "", taste: "", soil: "", pairing: "", wineType: "red", imageData: null };
const sans = "'DM Sans', system-ui, sans-serif";
const serif = "'DM Serif Display', Georgia, serif";
const inputStyle = {
  width: "100%", background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.1)",
  borderRadius: 8, padding: "10px 12px", color: "#f0ebe3", fontSize: 14,
  fontFamily: "inherit", boxSizing: "border-box", outline: "none",
};

/* ── AI auto-fill ── */
async function aiAutoFill(name, imageBase64) {
  const systemPrompt = `You are a wine expert. Given a wine name and/or bottle label photo, return ONLY a JSON object with: "name" (full corrected name), "grape", "region", "year" (number or null), "taste" (1-2 sentences), "soil", "pairing" (1-2 sentences), "wineType" (one of "red","white","rosé","orange"). No markdown, no backticks.`;
  const content = [];
  if (imageBase64) {
    const mediaType = imageBase64.startsWith("data:image/png") ? "image/png" : "image/jpeg";
    content.push({ type: "image", source: { type: "base64", media_type: mediaType, data: imageBase64.split(",")[1] } });
  }
  content.push({ type: "text", text: name ? `Wine: "${name}". Identify and fill all details.` : "Analyze this wine label and fill all details." });
  const res = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST", headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ model: "claude-sonnet-4-20250514", max_tokens: 1000, system: systemPrompt, messages: [{ role: "user", content }] }),
  });
  const data = await res.json();
  const text = data.content?.map((b) => b.text || "").join("") || "";
  return JSON.parse(text.replace(/```json|```/g, "").trim());
}

/* ── SVG Bottle ── */
function BottleSVG({ color = "#722F37", size = 120 }) {
  const id = "s" + Math.random().toString(36).slice(2, 6);
  return (
    <svg width={size} height={size * 1.6} viewBox="0 0 60 96" fill="none">
      <rect x="24" y="2" width="12" height="10" rx="2" fill="#8B7355" />
      <rect x="26" y="0" width="8" height="4" rx="1.5" fill="#A0926B" />
      <path d="M24 12 C24 12 20 24 20 32 L20 88 C20 92 24 94 30 94 C36 94 40 92 40 88 L40 32 C40 24 36 12 36 12 Z" fill={color} opacity="0.85" />
      <path d="M24 12 C24 12 20 24 20 32 L20 88 C20 92 24 94 30 94 C36 94 40 92 40 88 L40 32 C40 24 36 12 36 12 Z" fill={`url(#${id})`} />
      <rect x="22" y="50" width="16" height="20" rx="1" fill="#F5F0E8" opacity="0.9" />
      <line x1="25" y1="56" x2="35" y2="56" stroke="#ccc" strokeWidth="0.5" />
      <line x1="25" y1="59" x2="33" y2="59" stroke="#ccc" strokeWidth="0.5" />
      <line x1="25" y1="62" x2="35" y2="62" stroke="#ccc" strokeWidth="0.5" />
      <defs><linearGradient id={id} x1="20" y1="0" x2="40" y2="0"><stop offset="0%" stopColor="white" stopOpacity="0.15" /><stop offset="40%" stopColor="white" stopOpacity="0.0" /><stop offset="100%" stopColor="black" stopOpacity="0.1" /></linearGradient></defs>
    </svg>
  );
}

/* ── Overlay ── */
function Overlay({ onClose, children, wide }) {
  return (
    <div onClick={onClose} style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,0.6)", backdropFilter: "blur(8px)", display: "flex", alignItems: "center", justifyContent: "center", zIndex: 999, padding: 20 }}>
      <div onClick={(e) => e.stopPropagation()} style={{ background: "#1a1a1a", borderRadius: 16, padding: "32px 28px", maxWidth: wide ? 600 : 480, width: "100%", maxHeight: "90vh", overflowY: "auto", border: "1px solid rgba(255,255,255,0.08)" }}>
        {children}
      </div>
    </div>
  );
}

/* ══════════════════ WINE MODAL ══════════════════ */
function WineModal({ wine, mode, onSave, onClose, onDelete }) {
  const [form, setForm] = useState(wine || { ...EMPTY });
  const [preview, setPreview] = useState(wine?.imageData || null);
  const [aiLoading, setAiLoading] = useState(false);
  const [aiError, setAiError] = useState(null);
  const editing = mode === "edit" || mode === "add";
  const set = (k, v) => setForm((f) => ({ ...f, [k]: v }));

  const handleImage = (e) => {
    const file = e.target.files?.[0]; if (!file) return;
    const reader = new FileReader();
    reader.onload = (ev) => {
      const img = new Image();
      img.onload = () => {
        const canvas = document.createElement("canvas");
        const max = 800; let w = img.width, h = img.height;
        if (w > max || h > max) { const r = Math.min(max / w, max / h); w *= r; h *= r; }
        canvas.width = w; canvas.height = h;
        canvas.getContext("2d").drawImage(img, 0, 0, w, h);
        const data = canvas.toDataURL("image/jpeg", 0.8);
        setPreview(data); set("imageData", data);
      };
      img.src = ev.target.result;
    };
    reader.readAsDataURL(file);
  };

  const handleAiFill = async () => {
    if (!form.name?.trim() && !preview) { setAiError("Add a wine name or photo first"); return; }
    setAiLoading(true); setAiError(null);
    try {
      const r = await aiAutoFill(form.name, preview);
      setForm((f) => ({ ...f, name: r.name || f.name, grape: r.grape || f.grape, region: r.region || f.region, year: r.year || f.year, taste: r.taste || f.taste, soil: r.soil || f.soil, pairing: r.pairing || f.pairing, wineType: WINE_TYPES.some((t) => t.key === r.wineType) ? r.wineType : f.wineType }));
    } catch { setAiError("AI could not identify this wine. Try adding more details."); }
    setAiLoading(false);
  };

  return (
    <Overlay onClose={onClose}>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 24 }}>
        <h2 style={{ margin: 0, color: "#f0ebe3", fontSize: 22, fontWeight: 400, fontFamily: serif }}>{mode === "add" ? "Add Wine" : editing ? "Edit Wine" : form.name}</h2>
        <button onClick={onClose} style={{ background: "none", border: "none", color: "#888", fontSize: 24, cursor: "pointer", lineHeight: 1 }}>×</button>
      </div>
      <div style={{ display: "flex", justifyContent: "center", alignItems: "center", marginBottom: 20, background: "rgba(255,255,255,0.03)", borderRadius: 12, padding: 20, minHeight: 160, border: "1px dashed rgba(255,255,255,0.08)" }}>
        {preview ? <img src={preview} alt="" style={{ maxHeight: 180, maxWidth: "100%", borderRadius: 6, objectFit: "contain" }} /> : <BottleSVG color={typeColor(form.wineType)} size={70} />}
      </div>
      {editing && (
        <label style={{ display: "block", textAlign: "center", marginBottom: 12, padding: "8px 16px", background: "rgba(255,255,255,0.05)", borderRadius: 8, cursor: "pointer", color: "#a89f91", fontSize: 13, letterSpacing: 0.5 }}>
          {preview ? "Change photo" : "Upload bottle photo"}
          <input type="file" accept="image/*" onChange={handleImage} style={{ display: "none" }} />
        </label>
      )}
      {editing && (
        <button onClick={handleAiFill} disabled={aiLoading} style={{ width: "100%", padding: "10px 0", marginBottom: 20, borderRadius: 8, background: aiLoading ? "rgba(120,100,220,0.1)" : "linear-gradient(135deg, rgba(120,100,220,0.15), rgba(180,120,200,0.15))", border: "1px solid rgba(140,110,220,0.25)", color: aiLoading ? "#8a80b0" : "#c4b0f0", fontSize: 14, cursor: aiLoading ? "default" : "pointer", fontFamily: sans, display: "flex", alignItems: "center", justifyContent: "center", gap: 8, transition: "all 0.2s" }}>
          {aiLoading ? (<><span style={{ display: "inline-block", width: 14, height: 14, border: "2px solid rgba(140,110,220,0.3)", borderTopColor: "#c4b0f0", borderRadius: "50%", animation: "aispin 0.8s linear infinite" }} />Analysing…</>) : (<>✦ Auto-fill with AI</>)}
        </button>
      )}
      {aiError && <p style={{ margin: "-12px 0 14px", color: "#c87070", fontSize: 12, fontFamily: sans, textAlign: "center" }}>{aiError}</p>}
      <style>{`@keyframes aispin { to { transform: rotate(360deg); } }`}</style>
      {FIELDS.map(({ key, label, type, multiline, required }) => (
        <div key={key} style={{ marginBottom: 14 }}>
          <label style={{ display: "block", color: "#7a7068", fontSize: 11, textTransform: "uppercase", letterSpacing: 1.5, marginBottom: 5, fontFamily: sans }}>{label}{required && " *"}</label>
          {editing ? (
            type === "wineType" ? (
              <div style={{ display: "flex", gap: 8 }}>{WINE_TYPES.map((t) => (<button key={t.key} onClick={() => set("wineType", t.key)} style={{ flex: 1, padding: "8px 0", borderRadius: 8, cursor: "pointer", fontSize: 13, fontFamily: sans, border: form.wineType === t.key ? `2px solid ${t.color}` : "1px solid rgba(255,255,255,0.1)", background: form.wineType === t.key ? `${t.color}22` : "rgba(255,255,255,0.03)", color: form.wineType === t.key ? t.color : "#888" }}>{t.label}</button>))}</div>
            ) : multiline ? (
              <textarea value={form[key] || ""} onChange={(e) => set(key, e.target.value)} rows={3} style={{ ...inputStyle, resize: "vertical" }} />
            ) : (
              <input type={type || "text"} value={form[key] || ""} onChange={(e) => set(key, e.target.value)} style={inputStyle} />
            )
          ) : (
            <p style={{ margin: 0, color: "#d4cbbf", fontSize: 15, lineHeight: 1.6, fontFamily: sans }}>
              {key === "wineType" ? (<span style={{ display: "inline-flex", alignItems: "center", gap: 8 }}><span style={{ width: 14, height: 14, borderRadius: "50%", background: typeColor(form.wineType), display: "inline-block", border: "1px solid rgba(255,255,255,0.1)" }} />{typeLabel(form.wineType)}</span>) : form[key] || "—"}
            </p>
          )}
        </div>
      ))}
      <div style={{ display: "flex", gap: 10, marginTop: 28 }}>
        {editing ? (
          <button onClick={() => { if (!form.name?.trim()) return; onSave(form); }} disabled={!form.name?.trim()} style={{ flex: 1, padding: "12px 0", background: form.name?.trim() ? "#7a3b2e" : "#333", color: form.name?.trim() ? "#f0ebe3" : "#666", border: "none", borderRadius: 10, fontSize: 15, cursor: form.name?.trim() ? "pointer" : "default", fontFamily: serif }}>{mode === "add" ? "Add to Collection" : "Save Changes"}</button>
        ) : (
          <>
            <button onClick={() => onSave({ ...form, _edit: true })} style={{ flex: 1, padding: "12px 0", background: "rgba(255,255,255,0.06)", color: "#c4b8a9", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 10, fontSize: 14, cursor: "pointer", fontFamily: sans }}>Edit</button>
            <button onClick={() => { if (confirm("Remove this wine from the collection?")) onDelete(form.id); }} style={{ padding: "12px 18px", background: "rgba(180,60,60,0.15)", color: "#c87070", border: "1px solid rgba(180,60,60,0.2)", borderRadius: 10, fontSize: 14, cursor: "pointer", fontFamily: sans }}>Remove</button>
          </>
        )}
      </div>
    </Overlay>
  );
}

/* ══════════════════ FLASHCARD PLAYER ══════════════════ */
function FlashcardPlayer({ deck, wines, onClose, onDelete }) {
  const deckWines = deck.wineIds.map((id) => wines.find((w) => w.id === id)).filter(Boolean);
  const [idx, setIdx] = useState(0);
  const [flipped, setFlipped] = useState(false);

  if (deckWines.length === 0) return (
    <Overlay onClose={onClose}>
      <p style={{ color: "#8a8078", fontFamily: sans, textAlign: "center", padding: 40 }}>No wines in this deck.</p>
    </Overlay>
  );

  const wine = deckWines[idx];
  const prev = () => { setIdx((i) => (i - 1 + deckWines.length) % deckWines.length); setFlipped(false); };
  const next = () => { setIdx((i) => (i + 1) % deckWines.length); setFlipped(false); };

  return (
    <div onClick={onClose} style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,0.75)", backdropFilter: "blur(12px)", display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", zIndex: 999, padding: 20 }}>
      <div onClick={(e) => e.stopPropagation()} style={{ width: "100%", maxWidth: 420, display: "flex", flexDirection: "column", alignItems: "center" }}>
        {/* Header */}
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", width: "100%", marginBottom: 16 }}>
          <h2 style={{ margin: 0, color: "#f0ebe3", fontSize: 18, fontWeight: 400, fontFamily: serif }}>{deck.name}</h2>
          <div style={{ display: "flex", gap: 8 }}>
            <button onClick={() => { if (confirm("Delete this flashcard deck?")) onDelete(deck.id); }} style={{ background: "none", border: "none", color: "#c87070", fontSize: 13, cursor: "pointer", fontFamily: sans }}>Delete</button>
            <button onClick={onClose} style={{ background: "none", border: "none", color: "#888", fontSize: 22, cursor: "pointer", lineHeight: 1 }}>×</button>
          </div>
        </div>

        {/* Counter */}
        <p style={{ margin: "0 0 12px", color: "#6a6058", fontSize: 13, fontFamily: sans }}>{idx + 1} / {deckWines.length}</p>

        {/* Card */}
        <div onClick={() => setFlipped(!flipped)}
          style={{
            width: "100%", minHeight: 380, borderRadius: 16, cursor: "pointer", position: "relative",
            perspective: 1000, marginBottom: 20,
          }}>
          <div style={{
            width: "100%", minHeight: 380, position: "relative",
            transformStyle: "preserve-3d", transition: "transform 0.5s ease",
            transform: flipped ? "rotateY(180deg)" : "rotateY(0deg)",
          }}>
            {/* Front */}
            <div style={{
              position: "absolute", width: "100%", minHeight: 380, backfaceVisibility: "hidden",
              background: "linear-gradient(145deg, #1e1e1e, #161616)", borderRadius: 16,
              border: "1px solid rgba(255,255,255,0.08)", display: "flex", flexDirection: "column",
              alignItems: "center", justifyContent: "center", padding: 32, boxSizing: "border-box",
            }}>
              {wine.imageData ? (
                <img src={wine.imageData} alt="" style={{ maxHeight: 180, maxWidth: "100%", objectFit: "contain", borderRadius: 8, marginBottom: 20 }} />
              ) : (
                <div style={{ marginBottom: 20 }}><BottleSVG color={typeColor(wine.wineType)} size={80} /></div>
              )}
              <p style={{ margin: 0, color: "#f0ebe3", fontSize: 20, fontFamily: serif, textAlign: "center", lineHeight: 1.4 }}>{wine.name}</p>
              {wine.year && <p style={{ margin: "6px 0 0", color: "#8a8078", fontSize: 14, fontFamily: sans }}>{wine.year}</p>}
              <p style={{ margin: "20px 0 0", color: "#4a4440", fontSize: 12, fontFamily: sans }}>Tap to reveal details</p>
            </div>

            {/* Back */}
            <div style={{
              position: "absolute", width: "100%", minHeight: 380, backfaceVisibility: "hidden",
              transform: "rotateY(180deg)",
              background: "linear-gradient(145deg, #1e1e1e, #161616)", borderRadius: 16,
              border: "1px solid rgba(255,255,255,0.08)", padding: 28, boxSizing: "border-box",
              overflowY: "auto",
            }}>
              <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 20 }}>
                <span style={{ width: 16, height: 16, borderRadius: "50%", background: typeColor(wine.wineType), display: "inline-block", border: "1px solid rgba(255,255,255,0.1)", flexShrink: 0 }} />
                <h3 style={{ margin: 0, color: "#f0ebe3", fontSize: 18, fontWeight: 400, fontFamily: serif }}>{wine.name}</h3>
              </div>
              {DETAIL_FIELDS.map(({ key, label }) => {
                const val = key === "wineType" ? typeLabel(wine.wineType) : wine[key];
                if (!val) return null;
                return (
                  <div key={key} style={{ marginBottom: 14 }}>
                    <p style={{ margin: 0, color: "#7a7068", fontSize: 10, textTransform: "uppercase", letterSpacing: 1.5, fontFamily: sans }}>{label}</p>
                    <p style={{ margin: "3px 0 0", color: "#d4cbbf", fontSize: 14, lineHeight: 1.5, fontFamily: sans }}>{val}</p>
                  </div>
                );
              })}
              <p style={{ margin: "16px 0 0", color: "#4a4440", fontSize: 12, fontFamily: sans, textAlign: "center" }}>Tap to see front</p>
            </div>
          </div>
        </div>

        {/* Nav */}
        <div style={{ display: "flex", gap: 16, alignItems: "center" }}>
          <button onClick={prev} style={{ width: 44, height: 44, borderRadius: "50%", background: "rgba(255,255,255,0.06)", border: "1px solid rgba(255,255,255,0.1)", color: "#c4b8a9", fontSize: 20, cursor: "pointer", display: "flex", alignItems: "center", justifyContent: "center" }}>‹</button>
          <button onClick={next} style={{ width: 44, height: 44, borderRadius: "50%", background: "rgba(255,255,255,0.06)", border: "1px solid rgba(255,255,255,0.1)", color: "#c4b8a9", fontSize: 20, cursor: "pointer", display: "flex", alignItems: "center", justifyContent: "center" }}>›</button>
        </div>
      </div>
    </div>
  );
}

/* ══════════════════ SMALL COMPONENTS ══════════════════ */
function NewFolderModal({ onSave, onClose }) {
  const [name, setName] = useState("");
  return (
    <Overlay onClose={onClose}>
      <h2 style={{ margin: "0 0 20px", color: "#f0ebe3", fontSize: 20, fontWeight: 400, fontFamily: serif }}>New Folder</h2>
      <label style={{ display: "block", color: "#7a7068", fontSize: 11, textTransform: "uppercase", letterSpacing: 1.5, marginBottom: 5, fontFamily: sans }}>Folder Name</label>
      <input value={name} onChange={(e) => setName(e.target.value)} placeholder="e.g. Friday Wine Tasting" autoFocus style={{ ...inputStyle, marginBottom: 24 }} />
      <button onClick={() => { if (name.trim()) onSave(name.trim()); }} disabled={!name.trim()} style={{ width: "100%", padding: "12px 0", background: name.trim() ? "#7a3b2e" : "#333", color: name.trim() ? "#f0ebe3" : "#666", border: "none", borderRadius: 10, fontSize: 15, cursor: name.trim() ? "pointer" : "default", fontFamily: serif }}>Create Folder</button>
    </Overlay>
  );
}

function NewDeckModal({ onSave, onClose }) {
  const [name, setName] = useState("");
  return (
    <Overlay onClose={onClose}>
      <h2 style={{ margin: "0 0 20px", color: "#f0ebe3", fontSize: 20, fontWeight: 400, fontFamily: serif }}>Name Your Flashcard Deck</h2>
      <input value={name} onChange={(e) => setName(e.target.value)} placeholder="e.g. Bordeaux Study" autoFocus style={{ ...inputStyle, marginBottom: 24 }} />
      <button onClick={() => { if (name.trim()) onSave(name.trim()); }} disabled={!name.trim()} style={{ width: "100%", padding: "12px 0", background: name.trim() ? "#5a3d6e" : "#333", color: name.trim() ? "#f0ebe3" : "#666", border: "none", borderRadius: 10, fontSize: 15, cursor: name.trim() ? "pointer" : "default", fontFamily: serif }}>Create Deck</button>
    </Overlay>
  );
}

function AddToFolderModal({ wines, alreadyIn, onSave, onClose }) {
  const [selected, setSelected] = useState(new Set());
  const available = wines.filter((w) => !alreadyIn.includes(w.id));
  const toggle = (id) => setSelected((s) => { const n = new Set(s); n.has(id) ? n.delete(id) : n.add(id); return n; });
  return (
    <Overlay onClose={onClose} wide>
      <h2 style={{ margin: "0 0 6px", color: "#f0ebe3", fontSize: 20, fontWeight: 400, fontFamily: serif }}>Add Wines to Folder</h2>
      <p style={{ margin: "0 0 20px", color: "#6a6058", fontSize: 13, fontFamily: sans }}>Select wines from your collection</p>
      {available.length === 0 ? (
        <p style={{ color: "#5a5048", fontSize: 14, fontFamily: sans, textAlign: "center", padding: "30px 0" }}>{wines.length === 0 ? "Your collection is empty." : "All wines are already in this folder."}</p>
      ) : (
        <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(140px, 1fr))", gap: 10, marginBottom: 24, maxHeight: 360, overflowY: "auto" }}>
          {available.map((w) => { const a = selected.has(w.id); return (
            <div key={w.id} onClick={() => toggle(w.id)} style={{ cursor: "pointer", padding: "14px 10px", borderRadius: 10, textAlign: "center", background: a ? "rgba(122,59,46,0.2)" : "rgba(255,255,255,0.03)", border: a ? "2px solid #7a3b2e" : "1px solid rgba(255,255,255,0.06)", transition: "all 0.15s" }}>
              {w.imageData ? <img src={w.imageData} alt="" style={{ height: 60, objectFit: "contain", borderRadius: 4, marginBottom: 8 }} /> : <div style={{ marginBottom: 8 }}><BottleSVG color={typeColor(w.wineType)} size={30} /></div>}
              <p style={{ margin: 0, fontSize: 12, color: "#f0ebe3", fontFamily: serif, lineHeight: 1.3 }}>{w.name}</p>
            </div>
          ); })}
        </div>
      )}
      {available.length > 0 && <button onClick={() => { if (selected.size) onSave([...selected]); }} disabled={!selected.size} style={{ width: "100%", padding: "12px 0", background: selected.size ? "#7a3b2e" : "#333", color: selected.size ? "#f0ebe3" : "#666", border: "none", borderRadius: 10, fontSize: 15, cursor: selected.size ? "pointer" : "default", fontFamily: serif }}>Add {selected.size || ""} {selected.size === 1 ? "Wine" : "Wines"}</button>}
    </Overlay>
  );
}

function WineCard({ wine, onClick, onRemoveFromFolder, selectable, selected, onToggle }) {
  const [hover, setHover] = useState(false);
  return (
    <div onClick={selectable ? () => onToggle(wine.id) : onClick} onMouseEnter={() => setHover(true)} onMouseLeave={() => setHover(false)}
      style={{
        cursor: "pointer", display: "flex", flexDirection: "column", alignItems: "center",
        justifyContent: "flex-end", padding: "24px 16px 18px", position: "relative",
        background: selected ? "rgba(90,61,110,0.15)" : hover ? "rgba(255,255,255,0.06)" : "rgba(255,255,255,0.02)",
        border: selected ? "2px solid #7a5a9e" : "1px solid rgba(255,255,255,0.06)", borderRadius: 14,
        transition: "all 0.25s ease", transform: hover && !selectable ? "translateY(-4px)" : "none",
        boxShadow: hover && !selectable ? "0 12px 32px rgba(0,0,0,0.3)" : "none", minHeight: 240,
      }}>
      {selectable && (
        <div style={{ position: "absolute", top: 10, left: 10, width: 22, height: 22, borderRadius: 6, border: selected ? "2px solid #7a5a9e" : "2px solid rgba(255,255,255,0.15)", background: selected ? "#7a5a9e" : "transparent", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 13, color: "#fff", transition: "all 0.15s" }}>
          {selected && "✓"}
        </div>
      )}
      {onRemoveFromFolder && hover && !selectable && (
        <button onClick={(e) => { e.stopPropagation(); onRemoveFromFolder(wine.id); }} title="Remove from folder"
          style={{ position: "absolute", top: 8, right: 8, width: 24, height: 24, borderRadius: "50%", background: "rgba(180,60,60,0.3)", border: "none", color: "#c87070", fontSize: 14, cursor: "pointer", display: "flex", alignItems: "center", justifyContent: "center", lineHeight: 1 }}>×</button>
      )}
      {wine.imageData ? <img src={wine.imageData} alt="" style={{ maxHeight: 120, maxWidth: "100%", objectFit: "contain", borderRadius: 6, marginBottom: 14 }} /> : <div style={{ marginBottom: 14 }}><BottleSVG color={typeColor(wine.wineType)} size={55} /></div>}
      <p style={{ margin: 0, color: "#f0ebe3", fontSize: 14, fontWeight: 500, textAlign: "center", lineHeight: 1.4, fontFamily: serif }}>{wine.name}</p>
      {wine.year && <p style={{ margin: "4px 0 0", color: "#8a8078", fontSize: 12, fontFamily: sans }}>{wine.year}</p>}
      {wine.grape && <p style={{ margin: "2px 0 0", color: "#6a6058", fontSize: 11, textAlign: "center", fontFamily: sans }}>{wine.grape}</p>}
    </div>
  );
}

function FolderCard({ folder, wines, onClick }) {
  const [hover, setHover] = useState(false);
  const pw = wines.slice(0, 3);
  return (
    <div onClick={onClick} onMouseEnter={() => setHover(true)} onMouseLeave={() => setHover(false)}
      style={{ cursor: "pointer", padding: "20px 16px 18px", borderRadius: 14, background: hover ? "rgba(255,255,255,0.06)" : "rgba(255,255,255,0.02)", border: "1px solid rgba(255,255,255,0.08)", transition: "all 0.25s ease", transform: hover ? "translateY(-4px)" : "none", boxShadow: hover ? "0 12px 32px rgba(0,0,0,0.3)" : "none", minHeight: 240, display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center" }}>
      <div style={{ display: "flex", gap: 4, marginBottom: 16, alignItems: "flex-end" }}>
        {pw.length > 0 ? pw.map((w, i) => <div key={i} style={{ transform: `rotate(${(i - 1) * 8}deg)` }}><BottleSVG color={typeColor(w.wineType)} size={28} /></div>) : <div style={{ color: "#3a3a3a", fontSize: 36 }}>📁</div>}
      </div>
      <p style={{ margin: 0, color: "#f0ebe3", fontSize: 15, fontWeight: 500, textAlign: "center", fontFamily: serif }}>{folder.name}</p>
      <p style={{ margin: "4px 0 0", color: "#6a6058", fontSize: 12, fontFamily: sans }}>{folder.wineIds.length} {folder.wineIds.length === 1 ? "bottle" : "bottles"}</p>
    </div>
  );
}

function DeckCard({ deck, wines, onClick }) {
  const [hover, setHover] = useState(false);
  const dw = deck.wineIds.map((id) => wines.find((w) => w.id === id)).filter(Boolean);
  const colors = dw.slice(0, 4).map((w) => typeColor(w.wineType));
  return (
    <div onClick={onClick} onMouseEnter={() => setHover(true)} onMouseLeave={() => setHover(false)}
      style={{ cursor: "pointer", padding: "20px 16px 18px", borderRadius: 14, background: hover ? "rgba(90,61,110,0.1)" : "rgba(255,255,255,0.02)", border: "1px solid rgba(120,90,160,0.15)", transition: "all 0.25s ease", transform: hover ? "translateY(-4px)" : "none", boxShadow: hover ? "0 12px 32px rgba(0,0,0,0.3)" : "none", minHeight: 200, display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center" }}>
      {/* Stacked card icon */}
      <div style={{ position: "relative", width: 60, height: 50, marginBottom: 16 }}>
        {[2, 1, 0].map((i) => (
          <div key={i} style={{ position: "absolute", bottom: i * 4, left: i * 4, width: 48, height: 36, borderRadius: 6, background: colors[i] ? `${colors[i]}33` : "rgba(255,255,255,0.04)", border: `1px solid ${colors[i] ? `${colors[i]}55` : "rgba(255,255,255,0.08)"}` }} />
        ))}
      </div>
      <p style={{ margin: 0, color: "#f0ebe3", fontSize: 14, fontWeight: 500, textAlign: "center", fontFamily: serif }}>{deck.name}</p>
      <p style={{ margin: "4px 0 0", color: "#7a6890", fontSize: 12, fontFamily: sans }}>{deck.wineIds.length} cards</p>
    </div>
  );
}

function AddCard({ label, onClick, purple }) {
  const [hover, setHover] = useState(false);
  return (
    <div onClick={onClick} onMouseEnter={() => setHover(true)} onMouseLeave={() => setHover(false)}
      style={{ display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", padding: 24, border: `2px dashed ${hover ? (purple ? "rgba(120,90,160,0.4)" : "rgba(255,255,255,0.2)") : (purple ? "rgba(120,90,160,0.15)" : "rgba(255,255,255,0.08)")}`, borderRadius: 14, cursor: "pointer", minHeight: purple ? 200 : 240, transition: "border-color 0.2s" }}>
      <span style={{ fontSize: 36, color: purple ? "#5a4070" : "#4a4440", lineHeight: 1 }}>+</span>
      <span style={{ color: purple ? "#5a4070" : "#4a4440", fontSize: 13, marginTop: 8, fontFamily: sans }}>{label}</span>
    </div>
  );
}

/* ═══════════════════════ MAIN ═══════════════════════ */
export default function WineCollection() {
  const [wines, setWines] = useState([]);
  const [folders, setFolders] = useState([]);
  const [decks, setDecks] = useState([]);
  const [loading, setLoading] = useState(true);
  const [view, setView] = useState(null);
  const [wineModal, setWineModal] = useState(null);
  const [showNewFolder, setShowNewFolder] = useState(false);
  const [showAddToFolder, setShowAddToFolder] = useState(false);
  const [activeDeck, setActiveDeck] = useState(null);

  // Multi-select for flashcard creation
  const [selectMode, setSelectMode] = useState(false);
  const [selected, setSelected] = useState(new Set());
  const [showNewDeck, setShowNewDeck] = useState(false);

  const persist = useCallback(async (w, f, d) => {
    try { await window.storage.set("wine-app-data", JSON.stringify({ wines: w, folders: f, decks: d }), true); } catch (e) { console.error(e); }
  }, []);

  useEffect(() => {
    (async () => {
      try {
        const res = await window.storage.get("wine-app-data", true);
        if (res?.value) { const d = JSON.parse(res.value); setWines(d.wines || []); setFolders(d.folders || []); setDecks(d.decks || []); }
      } catch {}
      setLoading(false);
    })();
  }, []);

  const saveWine = (form) => {
    if (form._edit) { delete form._edit; setWineModal({ wine: form, mode: "edit" }); return; }
    let next;
    if (form.id) { next = wines.map((w) => (w.id === form.id ? { ...form } : w)); }
    else { next = [...wines, { ...form, id: "w" + Date.now() }]; }
    setWines(next); persist(next, folders, decks); setWineModal(null);
  };
  const deleteWine = (id) => {
    const nw = wines.filter((w) => w.id !== id);
    const nf = folders.map((f) => ({ ...f, wineIds: f.wineIds.filter((i) => i !== id) }));
    const nd = decks.map((d) => ({ ...d, wineIds: d.wineIds.filter((i) => i !== id) }));
    setWines(nw); setFolders(nf); setDecks(nd); persist(nw, nf, nd); setWineModal(null);
  };
  const createFolder = (name) => { const nf = [...folders, { id: "f" + Date.now(), name, wineIds: [] }]; setFolders(nf); persist(wines, nf, decks); setShowNewFolder(false); };
  const deleteFolder = (fid) => { const nf = folders.filter((f) => f.id !== fid); setFolders(nf); persist(wines, nf, decks); setView(null); };
  const renameFolder = (fid, n) => { const nf = folders.map((f) => (f.id === fid ? { ...f, name: n } : f)); setFolders(nf); persist(wines, nf, decks); };
  const addWinesToFolder = (fid, ids) => { const nf = folders.map((f) => f.id === fid ? { ...f, wineIds: [...new Set([...f.wineIds, ...ids])] } : f); setFolders(nf); persist(wines, nf, decks); setShowAddToFolder(false); };
  const removeWineFromFolder = (fid, wid) => { const nf = folders.map((f) => f.id === fid ? { ...f, wineIds: f.wineIds.filter((i) => i !== wid) } : f); setFolders(nf); persist(wines, nf, decks); };

  // Flashcard deck CRUD
  const createDeck = (name, wineIds) => { const nd = [...decks, { id: "d" + Date.now(), name, wineIds }]; setDecks(nd); persist(wines, folders, nd); };
  const deleteDeck = (did) => { const nd = decks.filter((d) => d.id !== did); setDecks(nd); persist(wines, folders, nd); setActiveDeck(null); };

  const handleCreateDeckFromSelection = (name) => {
    createDeck(name, [...selected]);
    setSelected(new Set()); setSelectMode(false); setShowNewDeck(false);
  };
  const handleCreateDeckFromFolder = () => {
    if (!currentFolder) return;
    createDeck(currentFolder.name, [...currentFolder.wineIds]);
  };

  const toggleSelect = (id) => setSelected((s) => { const n = new Set(s); n.has(id) ? n.delete(id) : n.add(id); return n; });

  const currentFolder = view?.type === "folder" ? folders.find((f) => f.id === view.id) : null;
  const displayWines = currentFolder ? currentFolder.wineIds.map((id) => wines.find((w) => w.id === id)).filter(Boolean) : wines;

  const [editingName, setEditingName] = useState(false);
  const [tempName, setTempName] = useState("");

  return (
    <div style={{ minHeight: "100vh", background: "#111", color: "#f0ebe3", fontFamily: serif, padding: "40px 24px 80px" }}>
      <link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet" />

      <div style={{ maxWidth: 960, margin: "0 auto 36px" }}>
        {currentFolder ? (
          <div>
            <button onClick={() => { setView(null); setEditingName(false); setSelectMode(false); setSelected(new Set()); }} style={{ background: "none", border: "none", color: "#7a7068", fontSize: 13, cursor: "pointer", fontFamily: sans, padding: 0, marginBottom: 8, display: "flex", alignItems: "center", gap: 4 }}>← All Wines</button>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-end", flexWrap: "wrap", gap: 12 }}>
              <div>
                {editingName ? (
                  <input value={tempName} onChange={(e) => setTempName(e.target.value)} autoFocus
                    onBlur={() => { if (tempName.trim()) renameFolder(currentFolder.id, tempName.trim()); setEditingName(false); }}
                    onKeyDown={(e) => { if (e.key === "Enter") { if (tempName.trim()) renameFolder(currentFolder.id, tempName.trim()); setEditingName(false); } }}
                    style={{ ...inputStyle, fontSize: 28, fontFamily: serif, background: "transparent", border: "none", borderBottom: "1px solid rgba(255,255,255,0.2)", borderRadius: 0, padding: "0 0 4px", width: "auto" }} />
                ) : (
                  <h1 onClick={() => { setEditingName(true); setTempName(currentFolder.name); }} style={{ margin: 0, fontSize: 28, fontWeight: 400, cursor: "pointer" }} title="Click to rename">{currentFolder.name}</h1>
                )}
                <p style={{ margin: "6px 0 0", color: "#6a6058", fontSize: 14, fontFamily: sans, fontWeight: 300 }}>{currentFolder.wineIds.length} {currentFolder.wineIds.length === 1 ? "bottle" : "bottles"}</p>
              </div>
              <div style={{ display: "flex", gap: 10, flexShrink: 0, flexWrap: "wrap" }}>
                {currentFolder.wineIds.length > 0 && (
                  <button onClick={handleCreateDeckFromFolder} style={{ height: 42, padding: "0 16px", borderRadius: 21, background: "rgba(90,61,110,0.15)", border: "1px solid rgba(120,90,160,0.25)", color: "#b89fda", fontSize: 13, cursor: "pointer", fontFamily: sans }}>✦ Create Flashcards</button>
                )}
                <button onClick={() => setShowAddToFolder(true)} style={{ height: 42, padding: "0 18px", borderRadius: 21, background: "#7a3b2e", border: "none", color: "#f0ebe3", fontSize: 14, cursor: "pointer", fontFamily: sans }}>+ Add wines</button>
                <button onClick={() => { if (confirm(`Delete folder "${currentFolder.name}"?`)) deleteFolder(currentFolder.id); }} style={{ height: 42, padding: "0 14px", borderRadius: 21, background: "rgba(180,60,60,0.12)", border: "1px solid rgba(180,60,60,0.2)", color: "#c87070", fontSize: 13, cursor: "pointer", fontFamily: sans }}>Delete folder</button>
              </div>
            </div>
          </div>
        ) : (
          <>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-end", marginBottom: 32 }}>
              <div>
                <h1 style={{ margin: 0, fontSize: 32, fontWeight: 400, letterSpacing: -0.5 }}>Wine Collection</h1>
                <p style={{ margin: "6px 0 0", color: "#6a6058", fontSize: 14, fontFamily: sans, fontWeight: 300 }}>{wines.length} {wines.length === 1 ? "bottle" : "bottles"}</p>
              </div>
              <div style={{ display: "flex", gap: 10, flexShrink: 0 }}>
                {wines.length > 0 && (
                  <button onClick={() => { setSelectMode(!selectMode); setSelected(new Set()); }}
                    style={{ height: 42, padding: "0 16px", borderRadius: 21, background: selectMode ? "rgba(90,61,110,0.2)" : "rgba(255,255,255,0.06)", border: selectMode ? "1px solid rgba(120,90,160,0.3)" : "1px solid rgba(255,255,255,0.1)", color: selectMode ? "#b89fda" : "#a89f91", fontSize: 13, cursor: "pointer", fontFamily: sans }}>
                    {selectMode ? "Cancel" : "✦ Select for Flashcards"}
                  </button>
                )}
                <button onClick={() => setWineModal({ wine: { ...EMPTY }, mode: "add" })}
                  style={{ width: 46, height: 46, borderRadius: "50%", background: "#7a3b2e", border: "none", color: "#f0ebe3", fontSize: 28, cursor: "pointer", display: "flex", alignItems: "center", justifyContent: "center", lineHeight: 1, transition: "transform 0.2s" }}
                  onMouseEnter={(e) => (e.currentTarget.style.transform = "scale(1.1)")} onMouseLeave={(e) => (e.currentTarget.style.transform = "scale(1)")}>+</button>
              </div>
            </div>
            {(folders.length > 0 || !loading) && (
              <div style={{ marginBottom: 36 }}>
                <h2 style={{ margin: "0 0 14px", fontSize: 16, fontWeight: 400, color: "#8a8078", fontFamily: sans }}>Folders</h2>
                <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(160px, 1fr))", gap: 14 }}>
                  {folders.map((f) => <FolderCard key={f.id} folder={f} wines={f.wineIds.map((id) => wines.find((w) => w.id === id)).filter(Boolean)} onClick={() => setView({ type: "folder", id: f.id })} />)}
                  <AddCard label="New folder" onClick={() => setShowNewFolder(true)} />
                </div>
              </div>
            )}
            <h2 style={{ margin: "0 0 14px", fontSize: 16, fontWeight: 400, color: "#8a8078", fontFamily: sans }}>All Wines</h2>
          </>
        )}
      </div>

      {/* Wine grid */}
      <div style={{ maxWidth: 960, margin: "0 auto", display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(180px, 1fr))", gap: 16 }}>
        {displayWines.map((w) => (
          <WineCard key={w.id} wine={w}
            onClick={() => setWineModal({ wine: w, mode: "view" })}
            onRemoveFromFolder={currentFolder ? (wid) => removeWineFromFolder(currentFolder.id, wid) : undefined}
            selectable={selectMode} selected={selected.has(w.id)} onToggle={toggleSelect} />
        ))}
        {!currentFolder && !loading && !selectMode && <AddCard label="Add wine" onClick={() => setWineModal({ wine: { ...EMPTY }, mode: "add" })} />}
      </div>

      {loading && <p style={{ textAlign: "center", color: "#6a6058", marginTop: 60, fontFamily: sans }}>Loading collection…</p>}
      {!loading && displayWines.length === 0 && !currentFolder && <p style={{ textAlign: "center", color: "#5a5048", marginTop: 20, fontSize: 15, fontFamily: sans, fontWeight: 300 }}>Your collection is empty — tap <strong>+</strong> to add your first bottle.</p>}
      {!loading && displayWines.length === 0 && currentFolder && <p style={{ textAlign: "center", color: "#5a5048", marginTop: 20, fontSize: 15, fontFamily: sans, fontWeight: 300 }}>This folder is empty — add wines from your collection.</p>}

      {/* ── Flashcard Decks section (main view only) ── */}
      {!currentFolder && !loading && (
        <div style={{ maxWidth: 960, margin: "48px auto 0" }}>
          <h2 style={{ margin: "0 0 14px", fontSize: 16, fontWeight: 400, color: "#8a8078", fontFamily: sans }}>Flashcard Decks</h2>
          {decks.length === 0 && !selectMode ? (
            <p style={{ color: "#4a4440", fontSize: 14, fontFamily: sans }}>No decks yet — select wines or use a folder to create flashcards.</p>
          ) : (
            <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(160px, 1fr))", gap: 14 }}>
              {decks.map((d) => <DeckCard key={d.id} deck={d} wines={wines} onClick={() => setActiveDeck(d)} />)}
            </div>
          )}
        </div>
      )}

      {/* ── Selection floating bar ── */}
      {selectMode && selected.size > 0 && (
        <div style={{
          position: "fixed", bottom: 24, left: "50%", transform: "translateX(-50%)",
          background: "#2a1f35", border: "1px solid rgba(120,90,160,0.3)", borderRadius: 16,
          padding: "14px 24px", display: "flex", alignItems: "center", gap: 16,
          boxShadow: "0 12px 40px rgba(0,0,0,0.5)", zIndex: 900,
        }}>
          <span style={{ color: "#b89fda", fontSize: 14, fontFamily: sans, whiteSpace: "nowrap" }}>{selected.size} wine{selected.size > 1 ? "s" : ""} selected</span>
          <button onClick={() => setShowNewDeck(true)}
            style={{ padding: "10px 20px", borderRadius: 10, background: "#7a5a9e", border: "none", color: "#f0ebe3", fontSize: 14, cursor: "pointer", fontFamily: sans, fontWeight: 500, whiteSpace: "nowrap" }}>
            Create Flashcard Deck
          </button>
        </div>
      )}

      {/* Modals */}
      {wineModal && <WineModal wine={wineModal.wine} mode={wineModal.mode} onSave={saveWine} onClose={() => setWineModal(null)} onDelete={deleteWine} />}
      {showNewFolder && <NewFolderModal onSave={createFolder} onClose={() => setShowNewFolder(false)} />}
      {showAddToFolder && currentFolder && <AddToFolderModal wines={wines} alreadyIn={currentFolder.wineIds} onSave={(ids) => addWinesToFolder(currentFolder.id, ids)} onClose={() => setShowAddToFolder(false)} />}
      {showNewDeck && <NewDeckModal onSave={handleCreateDeckFromSelection} onClose={() => setShowNewDeck(false)} />}
      {activeDeck && <FlashcardPlayer deck={activeDeck} wines={wines} onClose={() => setActiveDeck(null)} onDelete={deleteDeck} />}
    </div>
  );
}
cd /path/to/your/code
git init
git add .
git commit -m "Initial commit"
