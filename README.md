# ============================================================
# EMOTION BASED PLAYLIST & MOTIVATION SYSTEM (STREAMLIT)
# PART 1: CORE SYSTEM + CAMERA + PLAYLIST
# ============================================================

import streamlit as st
import cv2
import numpy as np
import random
import time
from datetime import datetime
from PIL import Image

# ============================================================
# APP CONFIGURATION
# ============================================================

st.set_page_config(
    page_title="Emotion Based Playlist System",
    page_icon="🎭",
    layout="wide"
)

APP_TITLE = "🎭 Emotion Based Playlist & Motivation System"

# ============================================================
# SONG DATABASE (PLAYLIST BASED)
# ============================================================

SONG_DATABASE = {
    "Happy": [
        "Happy – Pharrell Williams",
        "Uptown Funk – Bruno Mars",
        "Can't Stop The Feeling – Justin Timberlake",
        "On Top of the World – Imagine Dragons",
        "Good Life – OneRepublic",
        "Best Day of My Life – American Authors",
        "Walking on Sunshine – Katrina & The Waves",
        "Love Myself – Hailee Steinfeld",
        "Love You Zindagi – Amit Trivedi",
        "Ilahi – Arijit Singh",
        "Sooraj Dooba Hain – A.R. Rahman",
        "Badtameez Dil – Benny Dayal"
    ],
    "Sad": [
        "Fix You – Coldplay",
        "Let Her Go – Passenger",
        "Someone Like You – Adele",
        "Heal The World – Michael Jackson",
        "All of Me – John Legend",
        "Say Something – A Great Big World",
        "The Scientist – Coldplay",
         "Skinny Love – Bon Iver",
        "Channa Mereya – Arijit Singh",
        "Tujhe Kitna Chahne Lage – Arijit Singh",
        "Agar Tum Saath Ho – Alka Yagnik & Arijit Singh",
        "Bekhayali – Arijit Singh"
    ],
    "Angry": [
        "Beliver – Imagine Dragons",
        "Lose Yourself – Eminem",
        "Stronger – Kanye West",
        "Eye of the Tiger – Survivor",
        "Numb – Linkin Park",
        "Till I Collapse – Eminem",
        "Remember The Name – Fort Minor",
        "Ez-Ez - Diljit Dosanjh",
        "Ramba Ho - Bappi Lahiri",
        "Killing In The Name – Rage Against The Machine",
        "Break Stuff – Limp Bizkit",
        "Jai Ho – A.R. Rahman",
        "Malhari – Vishal Dadlani",
        "Aarambh Hai Prachand – Sukhwinder Singh",
        "Zinda – Siddharth Mahadevan"
    ],
    "Neutral": [
        "Let It Be – Beatles",
        "Perfect – Ed Sheeran",
        "Demons – Imagine Dragons",
        "Someone You Loved – Lewis Capaldi",
        "Photograph – Ed Sheeran",
        "Halo – Beyoncé",
        "Ilahi – Arijit Singh",
        "Ikatara – Arijit Singh",
        "Phir Le Aaya Dil – Rekha Bhardwaj",
        "Chand Sifarish – Arijit Singh"
    ]
}

# ============================================================
# MOTIVATIONAL QUOTES
# ============================================================

QUOTE_DATABASE = {
    "Happy": [
        "Happiness is contagious. Spread it.",
        "Your smile is your power.",
        "Joy is your natural state.",
        "For every minute you are angry you lose sixty seconds of happiness.",
        "Folks are usually about as happy as they make their minds up to be.",
        "Happiness is when what you think, what you say, and what you do are in harmony.",
        "We could never learn to be brave and patient, if there were only joy in the world.",
        "The purpose of our lives is to be happy.",
        "Happiness depends upon ourselves.",
        "Count your age by friends, not years. Count your life by smiles, not tears.",
        "Happiness is not by chance, but by choice."
    ],
    "Sad": [
        "Every storm runs out of rain.",
        "You are stronger than this moment.",
        "Pain is temporary. Growth is permanent.",
         "This too shall pass.",
        "Tough times never last, but tough people do.",
        "Life's under no obligation to give us what we expect.",
        "The wound is the place where the Light enters you.",
        "One must not let oneself be overwhelmed by sadness.",
        "Sadness flies away on the wings of time.",
        "The greater your storm, the brighter your rainbow.",
        "Even the darkest night will end and the sun will rise."
    ],
    "Angry": [
        "Calmness is true strength.",
        "Pause. Breathe. Reset.",
        "Anger fades, wisdom stays.",
        "Speak when you are angry and you will make the best speech you will ever regret.",
        "For every minute you remain angry, you give up sixty seconds of peace of mind.",
        "Anger makes you smaller, while forgiveness forces you to grow beyond what you were.",
        "The best fighter is never angry.",
        "Anger is a wind which blows out the lamp of the mind.",
        "The best remedy for anger is delay.",
        "Anger is one letter short of danger.",
        "When angry, count to ten before you speak. If very angry, count to one hundred.",
        "He who angers you conquers you.",
        "Anger is a brief madness.",
        "Anger dwells only in the bosom of fools."
    ],
    "Neutral": [
        "Balance is the key to life.",
        "Stay focused and grounded.",
        "Consistency beats intensity.",
        "In the middle of difficulty lies opportunity.",
        "Peace comes from within. Do not seek it without.",
        "Happiness depends upon ourselves.",
        "The journey of a thousand miles begins with one step.",
        "Life is 10% what happens to us and 90% how we react to it.",
        "Act as if what you do makes a difference. It does.",
        "Keep your face always toward the sunshine—and shadows will fall behind you.",
        "The only way to do great work is to love what you do.",
        "You are never too old to set another goal or to dream a new dream.",
        "Believe you can and you're halfway there.",
        "What lies behind us and what lies before us are tiny matters compared to what lies within us."
    ]
}

# ============================================================
# UTILITY FUNCTIONS
# ============================================================

def generate_playlist(emotion, size=5):
    songs = SONG_DATABASE.get(emotion, SONG_DATABASE["Neutral"])
    random.shuffle(songs)
    return songs[:size]


def get_quote(emotion):
    return random.choice(QUOTE_DATABASE.get(emotion, QUOTE_DATABASE["Neutral"]))


# ============================================================
# EMOTION DETECTION LOGIC (RULE BASED)
# ============================================================

def estimate_emotion(face_gray):
    """
    Rule-based emotion detection using pixel intensity.
    Simple, explainable, viva-safe.
    """
    avg_intensity = np.mean(face_gray)

    if avg_intensity > 150:
        return "Happy"
    elif avg_intensity < 90:
        return "Sad"
    elif 90 <= avg_intensity <= 110:
        return "Angry"
    else:
        return "Neutral"


# ============================================================
# STREAMLIT UI
# ============================================================

st.title(APP_TITLE)
st.markdown("---")

tabs = st.tabs([
    "📷 Live Emotion Detection",
    "🎵 Playlist Generator",
    "💬 Motivation",
    "ℹ️ About Project"
])

# ============================================================
# TAB 1: LIVE EMOTION DETECTION
# ============================================================

with tabs[0]:
    st.header("📷 Live Emotion Detection")

    run_camera = st.checkbox("Start Camera")

    FRAME_WINDOW = st.image([])
    emotion_display = st.empty()

    if run_camera:
        cap = cv2.VideoCapture(0)

        while run_camera:
            ret, frame = cap.read()
            if not ret:
                st.warning("Unable to access camera")
                break

            gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

            # Take center region as face approximation
            h, w = gray.shape
            cx, cy = w // 2, h // 2
            face = gray[cy-100:cy+100, cx-100:cx+100]

            emotion = estimate_emotion(face)
            emotion_display.subheader(f"Detected Emotion: **{emotion}**")

            cv2.rectangle(frame, (cx-100, cy-100), (cx+100, cy+100), (0, 255, 0), 2)
            cv2.putText(
                frame,
                emotion,
                (cx-90, cy-110),
                cv2.FONT_HERSHEY_SIMPLEX,
                0.9,
                (0, 255, 0),
                2
            )

            FRAME_WINDOW.image(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB))
            time.sleep(0.03)

        cap.release()

# ============================================================
# TAB 2: PLAYLIST GENERATOR
# ============================================================

with tabs[1]:
    st.header("🎵 Emotion-Based Playlist Generator")

    selected_emotion = st.selectbox(
        "Select Emotion",
        ["Happy", "Sad", "Angry", "Neutral"]
    )

    playlist_size = st.slider(
        "Playlist Size",
        min_value=3,
        max_value=12,
        value=5
    )

    if st.button("Generate Playlist"):
        playlist = generate_playlist(selected_emotion, playlist_size)
        st.subheader(f"Playlist for {selected_emotion} Mood")

        for i, song in enumerate(playlist, start=1):
            st.write(f"{i}. {song}")

# ============================================================
# TAB 3: MOTIVATION
# ============================================================

with tabs[2]:
    st.header("💬 Motivational Refreshment")

    emotion_for_quote = st.selectbox(
        "Choose Emotion",
        ["Happy", "Sad", "Angry", "Neutral"],
        key="quote_emotion"
    )

    if st.button("Get Motivation"):
        quote = get_quote(emotion_for_quote)
        st.success(quote)

# ============================================================
# TAB 4: ABOUT PROJECT
# ============================================================

with tabs[3]:
    st.header("ℹ️ About This Project")

    st.markdown("""
    **Emotion-Based Playlist & Motivation System**

    - Uses webcam input
    - Detects emotion using rule-based image analysis
    - Generates emotion-specific music playlists
    - Provides motivational quotes
    - Built using **Streamlit + OpenCV**

    **Academic Level:** Intermediate  
    **Team Size:** 5 Members  
    **Purpose:** Mental refreshment through emotion-aware recommendations
    """)

# ====================== END OF PART 1 ======================
# ============================================================
# PART 2: HISTORY, PLAYLIST STORAGE & ANALYTICS (STREAMLIT)
# ============================================================

import json
from collections import Counter

# ============================================================
# FILE CONSTANTS
# ============================================================

EMOTION_HISTORY_FILE = "emotion_history.json"
PLAYLIST_HISTORY_FILE = "playlist_history.json"

# ============================================================
# HISTORY FILE HANDLING
# ============================================================

def load_emotion_history():
    if not os.path.exists(EMOTION_HISTORY_FILE):
        return []
    with open(EMOTION_HISTORY_FILE, "r") as f:
        return json.load(f)


def save_emotion_history(history):
    with open(EMOTION_HISTORY_FILE, "w") as f:
        json.dump(history, f, indent=4)


def log_emotion_history(emotion):
    history = load_emotion_history()
    entry = {
        "emotion": emotion,
        "timestamp": datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    }
    history.append(entry)
    save_emotion_history(history)


# ============================================================
# PLAYLIST HISTORY HANDLING
# ============================================================

def load_playlist_history():
    if not os.path.exists(PLAYLIST_HISTORY_FILE):
        return []
    with open(PLAYLIST_HISTORY_FILE, "r") as f:
        return json.load(f)


def save_playlist_history(history):
    with open(PLAYLIST_HISTORY_FILE, "w") as f:
        json.dump(history, f, indent=4)


def log_playlist_history(emotion, playlist):
    history = load_playlist_history()
    entry = {
        "emotion": emotion,
        "playlist": playlist,
        "timestamp": datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    }
    history.append(entry)
    save_playlist_history(history)


# ============================================================
# UPDATE TAB 1: LOG EMOTIONS AUTOMATICALLY
# ============================================================

if "last_logged_emotion" not in st.session_state:
    st.session_state.last_logged_emotion = None


def auto_log_emotion(emotion):
    if emotion != st.session_state.last_logged_emotion:
        log_emotion_history(emotion)
        st.session_state.last_logged_emotion = emotion


# Inject logging into live detection
with tabs[0]:
    if run_camera:
        auto_log_emotion(emotion)

# ============================================================
# UPDATE TAB 2: SAVE PLAYLIST HISTORY
# ============================================================

with tabs[1]:
    if st.button("Generate & Save Playlist"):
        playlist = generate_playlist(selected_emotion, playlist_size)
        log_playlist_history(selected_emotion, playlist)

        st.subheader(f"Saved Playlist for {selected_emotion}")
        for i, song in enumerate(playlist, 1):
            st.write(f"{i}. {song}")

# ============================================================
# ADD NEW TAB: EMOTION HISTORY
# ============================================================

tabs.append(st.tabs(["🧾 Emotion History"])[0])

with tabs[4]:
    st.header("🧾 Emotion History Timeline")

    history = load_emotion_history()

    if not history:
        st.warning("No emotion history available.")
    else:
        for entry in reversed(history):
            st.write(f"🕒 {entry['timestamp']} → **{entry['emotion']}**")

# ============================================================
# ADD NEW TAB: PLAYLIST HISTORY
# ============================================================

tabs.append(st.tabs(["🎼 Playlist History"])[0])

with tabs[5]:
    st.header("🎼 Generated Playlist History")

    playlist_history = load_playlist_history()

    if not playlist_history:
        st.warning("No playlist history available.")
    else:
        for record in reversed(playlist_history):
            st.subheader(f"{record['emotion']} | {record['timestamp']}")
            for song in record["playlist"]:
                st.write(f"- {song}")
            st.markdown("---")

# ============================================================
# ADD NEW TAB: ANALYTICS DASHBOARD
# ============================================================

tabs.append(st.tabs(["📊 Analytics Dashboard"])[0])

with tabs[6]:
    st.header("📊 Emotion Analytics")

    history = load_emotion_history()

    if not history:
        st.warning("No data for analytics.")
    else:
        emotions = [entry["emotion"] for entry in history]
        emotion_counts = Counter(emotions)

        st.subheader("Emotion Frequency")
        st.bar_chart(emotion_counts)

        most_common = emotion_counts.most_common(1)[0]
        st.success(f"Most Frequent Emotion: **{most_common[0]}** ({most_common[1]} times)")

        st.subheader("Mood Summary")
        if most_common[0] == "Happy":
            st.info("Overall mood appears positive and energetic.")
        elif most_common[0] == "Sad":
            st.info("User may need motivation and relaxation.")
        elif most_common[0] == "Angry":
            st.info("Stress detected. Calm and focus recommended.")
        else:
            st.info("User shows balanced emotional state.")

# ============================================================
# ADD CLEAR HISTORY OPTION
# ============================================================

tabs.append(st.tabs(["🧹 System Controls"])[0])

with tabs[7]:
    st.header("🧹 System Controls")

    if st.button("Clear Emotion History"):
        save_emotion_history([])
        st.success("Emotion history cleared.")

    if st.button("Clear Playlist History"):
        save_playlist_history([])
        st.success("Playlist history cleared.")

# ====================== END OF PART 2 ======================
