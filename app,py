import hashlib
import html
import io
import streamlit as st
from pypdf import PdfReader
import chromadb
from groq import Groq

# ---------- Settings: paste your Groq key here ----------


st.set_page_config(page_title="Chat with your PDF", page_icon="📄", layout="centered")

# ---------- Look and feel (Inter, tight letter spacing, soft cards) ----------
st.markdown("""
<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

.stApp { background:#F7F8F6; }
.stApp, .stAppp, .stApplabel, .stAppinput, .stApptextarea, .stAppbutton, .stAppli {
    font-family: 'Inter', sans-serif!important;
    letter-spacing:-0.011em;
    color:#14211E;
}

.stMarkdown, .hero, .stats, .stat, .section-label, .q, .a, .src, .chunk, .empty, .foot, .pill {
    font-family: 'Inter', sans-serif!important;
}

header[data-testid="stHeader"] { background:transparent; }
#MainMenu, footer, [data-testid="stToolbar"], [data-testid="stDecoration"] { display:none!important; }

.block-container {
    max-width:760px;
    padding-top:3.5rem;
    padding-bottom:7rem;
}

.hero { text-align:center; margin-bottom:1.75rem; }

.pill {
    display:inline-block;
    font-size:12px;
    font-weight:600;
    letter-spacing:0.02em;
    color:#0B6B3B;
    background:#DDF5E7;
    border:1px solid #BFEBD2;
    padding:5px 12px;
    border-radius:999px;
    margin-bottom:18px;
}

.heroh1 {
    font-family:'Inter', sans-serif;
    font-size:44px;
    font-weight:700;
    letter-spacing:-0.035em;
    line-height:1.08;
    color:#0F2E2A;
    margin:0 0 12px;
    padding:0;
}

.herop {
    font-size:16.5px;
    line-height:1.55;
    color:#5B6864;
    margin:0 auto;
    max-width:520px;
}

.stats {
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:10px;
    margin:6px 0 22px;
}

.stat {
    background:#FFFFFF;
    border:1px solid #E6EAE7;
    border-radius:14px;
    padding:14px 16px;
    box-shadow:0 1px 2px rgba(16,40,34,0.04);
}

.stat.v {
    font-size:22px;
    font-weight:700;
    letter-spacing:-0.03em;
    color:#0F2E2A;
    line-height:1.1;
}

.stat.l {
    font-size:12.5px;
    color:#6B7672;
    margin-top:4px;
}

.section-label {
    font-size:12px;
    font-weight:600;
    letter-spacing:0.06em;
    text-transform:uppercase;
    color:#6B7672;
    margin:26px 0 10px;
}

.q-wrap {
    display:flex;
    justify-content:flex-end;
    margin:22px 0 10px;
}

.q {
    background:#0F2E2A;
    color:#F2F7F4;
    padding:12px 18px;
    border-radius:18px 18px 4px 18px;
    font-size:15.5px;
    line-height:1.5;
    max-width:80%;
    letter-spacing:-0.011em;
}

.a {
    background:#FFFFFF;
    border:1px solid #E6EAE7;
    border-radius:18px;
    padding:18px 20px;
    box-shadow:0 4px 16px rgba(16,40,34,0.06);
}

.a.tag {
    font-size:12px;
    font-weight:600;
    letter-spacing:0.02em;
    color:#0B6B3B;
    margin-bottom:6px;
}

.a.txt {
    font-size:16px;
    line-height:1.6;
    color:#14211E;
}

.a.miss {
    background:#FFF8F2;
    border-color:#F6DCC8;
}

.a.miss.tag {
    color:#A4471F;
}

.a.err {
    background:#FFF4F4;
    border-color:#F3D0D0;
}

.a.err.tag {
    color:#A12C2C;
}

.src {
    background:#FFFFFF;
    border:1px solid #E6EAE7;
    border-radius:12px;
    padding:12px 14px;
    margin-bottom:8px;
}

.src.top {
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-bottom:8px;
}

.src.badge {
    font-size:11.5px;
    font-weight:600;
    color:#0B6B3B;
    background:#DDF5E7;
    padding:3px 9px;
    border-radius:999px;
    letter-spacing:0.01em;
}

.src.badge.off {
    color:#6B7672;
    background:#EEF1EF;
}

.src.score {
    font-size:12.5px;
    color:#6B7672;
    font-variant-numeric:tabular-nums;
}

.src.bar {
    height:5px;
    background:#EEF1EF;
    border-radius:999px;
    overflow:hidden;
    margin-bottom:10px;
}

.src.bar span {
    display:block;
    height:100%;
    background:linear-gradient(90deg,#3DDC84,#1FA463);
    border-radius:999px;
}

.src.bar.off span {
    background:#C9D1CD;
}

.src.body {
    font-size:14px;
    line-height:1.55;
    color:#3E4B47;
}

.chunk {
    background:#FFFFFF;
    border:1px solid #E6EAE7;
    border-radius:12px;
    padding:12px 14px;
    margin-bottom:8px;
}

.chunk.n {
    font-size:11.5px;
    font-weight:600;
    color:#6B7672;
    letter-spacing:0.04em;
    text-transform:uppercase;
    margin-bottom:4px;
}

.chunk.body {
    font-size:14px;
    line-height:1.55;
    color:#3E4B47;
}

.empty {
    text-align:center;
    color:#6B7672;
    font-size:14.5px;
    padding:26px 18px 8px;
    border:1px dashed #D5DCD8;
    border-radius:16px;
    background:#FBFCFB;
    margin-top:8px;
}

.foot {
    text-align:center;
    font-size:12.5px;
    color:#8A9591;
    margin-top:40px;
    letter-spacing:-0.005em;
}
</style>
""", unsafe_allow_html=True)

# ---------- Steps 3, 4, 5: read, cut, store ----------
@st.cache_resource(show_spinner=False)
def prepare(pdf_bytes, file_id):
    reader = PdfReader(io.BytesIO(pdf_bytes))
    text = ""

    for page in reader.pages:
        text += page.extract_text() or ""

    size, step = (100, 80) if len(text) < 3000 else (1000, 800)

    chunks = []
    for i in range(0, len(text), step):
        chunks.append(text[i:i + size])

    client = chromadb.Client()
    collection = client.get_or_create_collection(f"notes_{file_id}")

    if chunks:
        collection.upsert(
            documents=chunks,
            ids=[str(i) for i in range(len(chunks))]
        )

    return len(reader.pages), len(text), chunks, collection


# ---------- Steps 6 and 7: search, then ask ----------
def ask(question, collection):
    results = collection.query(
        query_texts=[question],
        n_results=min(3, collection.count())
    )

    found = list(zip(results["documents"][0], results["distances"][0]))
    picked = [doc for doc, dist in found[:2]]

    notes = "\n\n".join(picked)

    prompt = f"""
Answer ONLY using these notes.
If the answer is not in the notes, say "Not in your notes."

Notes:
{notes}

Question: {question}
"""

    try:
        ai=Groq(api_key=st.secrets["GROQ_API_KEY"])
        response = ai.chat.completions.create(
            model="openai/gpt-oss-20b",
            messages=[{"role": "user", "content": prompt}]
        )
        answer = response.choices[0].message.content
        error = False
    except Exception:
        answer = "Couldn't reach the AI. Check your Groq API key."
        error = True

    return {
        "question": question,
        "answer": answer,
        "error": error,
        "found": found
    }


def match_percent(distance):
    return max(0, min(100, round((1 - distance / 2) * 100)))


def clean(text):
    return html.escape(text.replace("\n", "").strip())


# ---------- Page ----------
st.markdown("""
<div class="hero">
<div class="pill">RAG · Retrieval-Augmented Generation</div>
<h1>Chat with your PDF</h1>
<p>Upload a PDF and ask questions. Answers come only from your document.</p>
</div>
""", unsafe_allow_html=True)

uploaded = st.file_uploader("Upload your PDF", type="pdf")

if "messages" not in st.session_state:
    st.session_state.messages = []

if uploaded is None:
    st.session_state.messages = []
    st.session_state.file_id = None

    st.markdown(
        '<div class="empty">Upload a PDF above to get started.</div>',
        unsafe_allow_html=True
    )

    st.chat_input("Upload a PDF first…", disabled=True)
    st.markdown('<div class="foot">Read → Cut → Store → Search → Ask</div>', unsafe_allow_html=True)
    st.stop()

pdf_bytes = uploaded.getvalue()
file_id = hashlib.md5(pdf_bytes).hexdigest()[:16]

if st.session_state.get("file_id") != file_id:
    st.session_state.file_id = file_id
    st.session_state.messages = []

with st.spinner("Reading, cutting and storing your PDF…"):
    pages, characters, chunks, collection = prepare(pdf_bytes, file_id)

st.markdown(f"""
<div class="stats">
<div class="stat"><div class="v">{pages}</div><div class="l">Pages read</div></div>
<div class="stat"><div class="v">{characters:,}</div><div class="l">Characters</div></div>
<div class="stat"><div class="v">{len(chunks)}</div><div class="l">Chunks</div></div>
<div class="stat"><div class="v">{collection.count()}</div><div class="l">Stored</div></div>
</div>
""", unsafe_allow_html=True)

if characters == 0:
    st.markdown(
        '<div class="warn-card"><b>No text found in this PDF.</b> It may be scanned.</div>',
        unsafe_allow_html=True
    )
    st.chat_input("This PDF has no text…", disabled=True)
    st.stop()

with st.expander("How your PDF was prepared"):
    for n, c in enumerate(chunks[:50]):
        st.markdown(
            f'<div class="chunk"><div class="n">Chunk {n}</div><div class="body">{clean(c)}</div></div>',
            unsafe_allow_html=True
        )
    if len(chunks) > 50:
        st.caption(f"Showing the first 50 of {len(chunks)} chunks.")

if not st.session_state.messages:
    st.markdown(
        '<div class="empty">Ask your first question below.</div>',
        unsafe_allow_html=True
    )
else:
    st.markdown('<div class="section-label">Conversation</div>', unsafe_allow_html=True)

    for m in st.session_state.messages:
        st.markdown(
            f'<div class="q-wrap"><div class="q">{clean(m["question"])}</div></div>',
            unsafe_allow_html=True
        )

        if m["error"]:
            kind, tag = "a err", "Something went wrong"
        elif "not in your notes" in m["answer"].lower():
            kind, tag = "a miss", "Not found in your PDF"
        else:
            kind, tag = "a", "Answer · from your PDF"

        st.markdown(
            f'<div class="{kind}"><div class="tag">{tag}</div><div class="txt">{clean(m["answer"])}</div></div>',
            unsafe_allow_html=True
        )

        used_count = min(2, len(m["found"]))
        with st.expander(f"Sources · {used_count} chunk{'s' if used_count != 1 else ''} used"):
            for rank, (doc, dist) in enumerate(m["found"]):
                used = rank < 2
                label = ["Best match", "2nd match", "Not used"][min(rank, 2)]
                pct = match_percent(dist)

                st.markdown(f"""
                <div class="src">
                    <div class="top">
                        <span class="badge{' ' if used else ' off'}">{label}</span>
                        <span class="score">{pct}% match · distance {dist:.3f}</span>
                    </div>
                    <div class="bar{' ' if used else ' off'}"><span style="width:{pct}%"></span></div>
                    <div class="body">{clean(doc)}</div>
                </div>
                """, unsafe_allow_html=True)

if st.session_state.messages:
    left, right = st.columns([3, 1])
    if right.button("Clear chat"):
        st.session_state.messages = []
        st.rerun()

question = st.chat_input("Ask a question about your PDF…")

if question:
    with st.spinner("Reading your notes…"):
        st.session_state.messages.append(ask(question, collection))
    st.rerun()

st.markdown('<div class="foot">Read → Cut → Store → Search → Ask</div>', unsafe_allow_html=True)
