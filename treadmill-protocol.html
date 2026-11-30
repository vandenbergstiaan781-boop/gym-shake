
"""Treadmill Protocol // 01 — Streamlit edition.

Flow: sealed envelope -> letter card -> one of three responses.
Each response button sends a push alert to https://ntfy.sh/gym_shake.
Optional: put a photo named background.jpg next to this file for the
background (a dark gradient is used if it's missing).
"""
import base64
import logging
import time
from functools import lru_cache
from pathlib import Path

import requests
import streamlit as st

NTFY_URL = "https://ntfy.sh/gym_shake"
log = logging.getLogger("treadmill-protocol")

st.set_page_config(
    page_title="Treadmill Protocol",
    page_icon="🥤",
    layout="centered",
    initial_sidebar_state="collapsed",
)

# ----------------------------------------------------------------- copy
FLAVORS = ["Chocolate", "Vanilla", "Strawberry", "Oreo"]
DRINKS = ["Coffee", "Cold drink", "You pick the spot"]
LINES = {
    "Chocolate": "Chocolate. Classic, confident, zero notes.",
    "Vanilla": "Vanilla. Bold to call it plain—I respect the restraint.",
    "Strawberry": "Strawberry. Good taste, and I’ll be stealing a sip.",
    "Oreo": "Oreo. Okay, now we’re talking. Extra straws incoming.",
    "Coffee": "Coffee. Strong choice. I’ll find somewhere with proper beans.",
    "Cold drink": "Cold drink. Refreshing and zero pressure—I’m in.",
    "You pick the spot": "Your spot, your call. I’ll just show up with good conversation.",
}
FLAVOR_DEFAULT = "No wrong answers. Okay, a few wrong answers."
DRINK_DEFAULT = "Pick a vibe, or surprise me. I’ll bring the conversation."

ASK_HTML = (
    '<span class="badge">TREADMILL PROTOCOL // 01</span>'
    '<div class="belt"></div>'
    '<div class="h1" role="heading" aria-level="1">No new treadmill rules—just a very serious experiment.</div>'
    "<p>I’ve been wanting to properly talk to you for a while now, and instead of just walking "
    "over like a normal person, I built a whole webpage and stuck a QR code on a treadmill. "
    "(Don't worry, my cardio is better than my subtlety.)</p>"
    '<p class="ask">Would you want to grab a milkshake with me sometime? '
    "Zero pressure—just good shakes and a proper chat.</p>"
    '<p class="sig">From Stiaan</p>'
)

# ----------------------------------------------------------------- state
for key, default in {
    "stage": "envelope",
    "selected_flavor": "",
    "selected_drink": "",
    "alert": None,
}.items():
    st.session_state.setdefault(key, default)


# ----------------------------------------------------------------- ntfy
def send_choice_notification(choice_text: str, extra_details: str = "") -> tuple[bool, str]:
    """POST the visitor's choice to ntfy. Returns (ok, error_message)."""
    body = f"{choice_text} — {extra_details}" if extra_details else choice_text
    try:
        resp = requests.post(
            NTFY_URL,
            data=body.encode("utf-8"),
            headers={"Title": "Gym QR Invite Update", "Priority": "high"},
            timeout=8,
        )
        resp.raise_for_status()
        return True, ""
    except requests.RequestException as exc:
        log.warning("ntfy notification failed: %s", exc)
        return False, str(exc)


def choose(next_stage: str, choice: str, extra: str = "") -> None:
    ok, _ = send_choice_notification(choice, extra)
    st.session_state.alert = {"ok": ok, "choice": choice, "extra": extra}
    st.session_state.stage = next_stage


def choose_yes() -> None:
    choose("yes", "YES - Milkshake", st.session_state.selected_flavor)


def choose_hang() -> None:
    choose("hang", "YES - Skip the milkshake, down to hang")


def choose_maybe() -> None:
    choose("maybe", "PASS - Points for effort, I'll pass for now")


def retry_alert() -> None:
    a = st.session_state.alert
    if a:
        ok, _ = send_choice_notification(a["choice"], a["extra"])
        a["ok"] = ok


def go(stage: str) -> None:
    st.session_state.stage = stage
    st.session_state.alert = None


def on_flavor() -> None:
    st.session_state.selected_flavor = st.session_state.flavor_pills or ""


def on_drink() -> None:
    st.session_state.selected_drink = st.session_state.drink_pills or ""


# ----------------------------------------------------------------- style
@lru_cache(maxsize=1)
def photo_url() -> str:
    path = Path(__file__).parent / "background.jpg"
    if path.exists():
        return f'url("data:image/jpeg;base64,{base64.b64encode(path.read_bytes()).decode()}")'
    return "none"


CSS = """
<style>
:root { --amber:#f2b45a; --amber-deep:#d9923a; --rose:#e58aa0; --text:#f3efe8; --muted:#b4b0a8;
        --line:#2f343e; --ink:#1a1306; --ease:cubic-bezier(.22,.8,.24,1); }
#MainMenu, footer, header[data-testid="stHeader"], [data-testid="stToolbar"],
[data-testid="stDecoration"], [data-testid="stStatusWidget"] { display:none !important; }
.stApp [data-stale="true"] { opacity:1 !important; transition:none !important; }
.stApp { background:#16181d; color:var(--text); }
.stApp::before { content:""; position:fixed; inset:0; z-index:0; pointer-events:none;
  background:
    radial-gradient(120% 85% at 50% 38%, rgba(14,16,20,.35), rgba(8,9,12,.94) 100%),
    linear-gradient(rgba(14,16,20,.55), rgba(14,16,20,.55)),
    __PHOTO__ center / cover no-repeat,
    linear-gradient(160deg, #262b34, #16181d 60%, #1f1b22); }
__BLOOM__
[data-testid="stMain"] { position:relative; z-index:1; }
.block-container { max-width:520px; padding:1rem 1rem 2rem !important; }
.stApp p, .stApp span, .stApp div { font-family: system-ui,-apple-system,"Segoe UI",Roboto,sans-serif; }

.badge { display:inline-block; font-size:.74rem; font-weight:700; letter-spacing:.16em; color:var(--amber);
  border:1px solid rgba(242,180,90,.45); border-radius:999px; padding:6px 14px; }
.belt { height:6px; margin:16px 0 18px; border-radius:3px; opacity:.85;
  background:repeating-linear-gradient(90deg, var(--amber) 0 18px, transparent 18px 32px);
  background-size:32px 100%; animation:run 1.1s linear infinite; }
@keyframes run { to { background-position:32px 0; } }
.h1 { font-size:clamp(1.9rem,8.2vw,2.6rem); line-height:1.08; letter-spacing:-.025em; font-weight:800;
  color:var(--text); margin-bottom:14px; }
.h2 { font-size:1.45rem; line-height:1.2; letter-spacing:-.02em; font-weight:800; color:var(--text); margin-bottom:8px; }
.card-p, .stApp [data-testid="stMarkdownContainer"] p { color:var(--muted); font-size:1rem; line-height:1.55; margin:0; }
.stApp [data-testid="stMarkdownContainer"] p + p { margin-top:12px; }
.stApp [data-testid="stMarkdownContainer"] p.ask { color:var(--text); }
.stApp [data-testid="stMarkdownContainer"] p.sig { margin-top:14px; font-family:Georgia,"Times New Roman",serif;
  font-style:italic; color:var(--amber); }
.stApp [data-testid="stMarkdownContainer"] p.status { color:var(--amber); font-weight:600; min-height:2.9em; }
.note { font-size:.92rem; font-weight:600; border-radius:12px; padding:8px 12px; }
.note.ok { color:#9be0b0; background:rgba(155,224,176,.10); }
.note.bad { color:#f1a6b8; background:rgba(229,138,160,.12); }

[class*="st-key-card_"] { position:relative; isolation:isolate; gap:.65rem;
  background:linear-gradient(165deg,#262a33,#1b1e25); border:1px solid rgba(242,180,90,.22);
  border-radius:24px; padding:22px 18px 20px;
  box-shadow:0 30px 60px -28px rgba(0,0,0,.75), 0 0 70px -18px rgba(242,180,90,.32);
  animation:rise .6s var(--ease) both; }
@keyframes rise { from { opacity:0; transform:translateY(18px) scale(.98); } to { opacity:1; transform:none; } }

/* buttons */
.stApp .stButton button { width:100%; min-height:54px; padding:12px 18px; border-radius:16px; font-weight:700;
  border:1.5px solid var(--line); background:transparent; color:var(--text);
  transition:transform .18s var(--ease), border-color .2s, background .2s; }
.stApp .stButton button p { color:inherit !important; font-weight:700; font-size:1rem; margin:0; }
.stApp .stButton button:hover { border-color:var(--muted); background:rgba(255,255,255,.04); color:var(--text); }
.stApp .stButton button:active { transform:scale(.97); }
.stApp .stButton button:focus-visible { outline:3px solid var(--rose); outline-offset:3px; }
.stApp .st-key-btn_yes button { background:linear-gradient(180deg,var(--amber),var(--amber-deep)); color:var(--ink);
  border-color:transparent; box-shadow:0 10px 28px -10px rgba(242,180,90,.6); }
.stApp .st-key-btn_yes button:hover { background:linear-gradient(180deg,var(--amber),var(--amber-deep)); border-color:transparent; }
.stApp [class*="st-key-back_"] button, .stApp .st-key-retry button { width:auto; min-height:48px; border:none;
  background:none; color:var(--muted); text-decoration:underline; text-underline-offset:4px; padding:8px 4px; }
.stApp [class*="st-key-back_"] button p, .stApp .st-key-retry button p { font-weight:500; }
[data-testid="stHorizontalBlock"] { gap:10px; }

/* pills */
.stApp button[data-testid^="stBaseButton-pills"] { min-height:48px; border-radius:999px; padding:10px 18px;
  border:1.5px solid var(--line); background:transparent; color:var(--text); font-weight:600; }
.stApp button[data-testid="stBaseButton-pillsActive"] { background:rgba(229,138,160,.16); border-color:var(--rose); }

/* envelope */
.env-stage { display:flex; justify-content:center; padding:12vh 0 3vh; }
.env-wrap { filter:drop-shadow(0 26px 28px rgba(0,0,0,.55)) drop-shadow(0 0 40px rgba(242,180,90,.16));
  animation:bob 3.6s ease-in-out infinite; }
.env-wrap.stop { animation:none; }
@keyframes bob { 50% { transform:translateY(-6px); } }
.env { position:relative; width:min(86vw,340px); aspect-ratio:3/2; perspective:1000px; }
.env > span { position:absolute; display:block; }
.env-back { inset:0; z-index:0; border-radius:6px; background:linear-gradient(180deg,#c7b08b,#b39970); }
.letter { left:7%; right:7%; top:8%; bottom:10%; z-index:1; border-radius:4px;
  background:repeating-linear-gradient(180deg,transparent 0 15px,rgba(150,110,60,.16) 15px 16px),#fbf5e9;
  box-shadow:0 -2px 10px rgba(0,0,0,.14); }
.env-front { inset:0; z-index:2; border-radius:6px;
  background:linear-gradient(155deg,rgba(255,255,255,.30),transparent 45%),
    repeating-linear-gradient(90deg,rgba(120,90,50,.035) 0 2px,transparent 2px 5px),
    linear-gradient(180deg,#e0cfb0,#d0bb95);
  clip-path:polygon(0 0,50% 54%,100% 0,100% 100%,0 100%); }
.folds { position:absolute; inset:0; width:100%; height:100%; z-index:2; pointer-events:none; }
.from { left:0; right:0; bottom:11%; z-index:4; text-align:center; font-family:Georgia,"Times New Roman",serif;
  font-style:italic; font-weight:700; font-size:1.2rem; color:#4a3822; }
.flap { left:0; top:0; width:100%; height:54%; z-index:3; transform-origin:50% 0; transform-style:preserve-3d; }
.flap-f, .flap-b { position:absolute; inset:0; backface-visibility:hidden; -webkit-backface-visibility:hidden; }
.flap-f { clip-path:polygon(0 0,100% 0,50% 100%); background:linear-gradient(180deg,#f3e8d2,#e4d2b2); }
.flap-b { clip-path:polygon(0 100%,100% 100%,50% 0); background:linear-gradient(0deg,#d6c19b,#c6af87);
  transform:rotateX(180deg); }
.seal { position:absolute; left:50%; top:100%; width:56px; height:56px; margin:-31px 0 0 -28px; border-radius:50%;
  display:grid; place-items:center; color:#fff3ec; font-family:Georgia,serif; font-weight:700; font-size:1.4rem;
  background:radial-gradient(circle at 35% 30%,#f1a6b8,#c24a68 72%);
  box-shadow:0 3px 8px rgba(0,0,0,.4), inset 0 0 0 3px rgba(255,255,255,.18);
  backface-visibility:hidden; -webkit-backface-visibility:hidden; }
.seal::after { content:""; position:absolute; inset:6px; border-radius:50%; border:1.5px solid rgba(255,243,236,.45); }
.is-open .flap { animation:flapopen .7s var(--ease) forwards; }
.is-open .letter { animation:letterup .6s var(--ease) .35s forwards; }
@keyframes flapopen { from { transform:rotateX(0); z-index:3; } 40% { z-index:3; } to { transform:rotateX(180deg); z-index:0; } }
@keyframes letterup { from { transform:translateY(0); } to { transform:translateY(-46%); } }

.stApp .st-key-open_btn { display:flex; justify-content:center; }
.stApp .st-key-open_btn button { width:auto; border:none; background:none; color:var(--muted); letter-spacing:.02em;
  animation:pulse 2.4s ease-in-out infinite; }
@keyframes pulse { 50% { opacity:.5; } }

@media (prefers-reduced-motion: reduce) {
  .belt, .env-wrap, .st-key-open_btn button, [class*="st-key-card_"], .is-open .flap, .is-open .letter { animation:none !important; }
  .is-open .flap { transform:rotateX(180deg); z-index:0; }
  .is-open .letter { transform:translateY(-46%); }
}
</style>
"""

BLOOM = (
    '.stApp::after { content:""; position:fixed; inset:0; z-index:0; pointer-events:none; opacity:.65;'
    " background:radial-gradient(65% 45% at 50% 36%, rgba(242,180,90,.30), transparent 70%); }"
)


def inject_css(bloom: bool) -> None:
    css = CSS.replace("__PHOTO__", photo_url()).replace("__BLOOM__", BLOOM if bloom else "")
    st.markdown(css, unsafe_allow_html=True)


def envelope_html(is_open: bool) -> str:
    return (
        '<div class="env-stage">'
        f'<div class="env-wrap{" stop" if is_open else ""}">'
        f'<div class="env{" is-open" if is_open else ""}" role="img" aria-label="Sealed envelope from Stiaan">'
        '<span class="env-back"></span><span class="letter"></span><span class="env-front"></span>'
        '<svg class="folds" viewBox="0 0 300 200" preserveAspectRatio="none" aria-hidden="true">'
        '<path d="M0 200 L150 108 L300 200 M0 0 L150 108 L300 0" fill="none" '
        'stroke="rgba(90,60,25,.28)" stroke-width="1.2" vector-effect="non-scaling-stroke"/></svg>'
        '<span class="from">From Stiaan</span>'
        '<span class="flap"><span class="flap-f"></span><span class="flap-b"></span>'
        '<span class="seal" aria-hidden="true">S</span></span>'
        "</div></div></div>"
    )


def render_alert() -> None:
    a = st.session_state.alert
    if not a:
        return
    if a["ok"]:
        st.markdown('<div class="note ok">✓ Message delivered to Stiaan.</div>', unsafe_allow_html=True)
    else:
        st.markdown(
            '<div class="note bad">Couldn’t deliver the message just now.</div>', unsafe_allow_html=True
        )
        st.button("Try sending again", key="retry", on_click=retry_alert)


# ----------------------------------------------------------------- pages
stage = st.session_state.stage
inject_css(bloom=stage not in ("envelope", "opening"))

if stage in ("envelope", "opening"):
    st.markdown(envelope_html(stage == "opening"), unsafe_allow_html=True)
    if stage == "envelope":
        st.button("Tap to open", key="open_btn", on_click=go, args=("opening",), use_container_width=True)
    else:
        time.sleep(1.5)
        st.session_state.stage = "ask"
        st.rerun()

elif stage == "ask":
    with st.container(key="card_ask"):
        st.markdown(ASK_HTML, unsafe_allow_html=True)
        st.button("Okay, that's funny—I'm down", key="btn_yes", on_click=choose_yes, use_container_width=True)
        col1, col2 = st.columns(2)
        with col1:
            st.button("I'm down to hang, skip the milkshake", key="btn_hang", on_click=choose_hang,
                      use_container_width=True)
        with col2:
            st.button("Points for effort, maybe later", key="btn_maybe", on_click=choose_maybe,
                      use_container_width=True)

elif stage == "yes":
    with st.container(key="card_yes"):
        st.markdown(
            '<div class="h2" role="heading" aria-level="2">Respect. Start picking a flavor—I’ll come say hi in a minute.</div>'
            "<p>Totally optional, but I’m taking notes.</p>",
            unsafe_allow_html=True,
        )
        st.pills("Milkshake flavor", FLAVORS, selection_mode="single",
                 default=st.session_state.selected_flavor or None,
                 key="flavor_pills", on_change=on_flavor, label_visibility="collapsed")
        status = LINES.get(st.session_state.selected_flavor, FLAVOR_DEFAULT)
        st.markdown(f'<p class="status" aria-live="polite">{status}</p>', unsafe_allow_html=True)
        render_alert()
        st.button("Back", key="back_yes", on_click=go, args=("ask",))

elif stage == "hang":
    with st.container(key="card_hang"):
        st.markdown(
            '<div class="h2" role="heading" aria-level="2">Noted: no milkshake. The hang is still very much on.</div>'
            "<p>Coffee, a cold drink, or you pick the spot—I’m easy.</p>",
            unsafe_allow_html=True,
        )
        st.pills("What to drink", DRINKS, selection_mode="single",
                 default=st.session_state.selected_drink or None,
                 key="drink_pills", on_change=on_drink, label_visibility="collapsed")
        status = LINES.get(st.session_state.selected_drink, DRINK_DEFAULT)
        st.markdown(f'<p class="status" aria-live="polite">{status}</p>', unsafe_allow_html=True)
        render_alert()
        st.button("Back", key="back_hang", on_click=go, args=("ask",))

elif stage == "maybe":
    with st.container(key="card_maybe"):
        st.markdown(
            '<div class="h2" role="heading" aria-level="2">Fair enough, at least the treadmill code worked. See you around.</div>'
            "<p>No hard feelings. The offer stands, and so does my cardio.</p>",
            unsafe_allow_html=True,
        )
        render_alert()
        st.button("Back", key="back_maybe", on_click=go, args=("ask",))
