# english-pronunciation-app
App chấm điểm phát âm tiếng Anh
import speech_recognition as sr
from difflib import SequenceMatcher

# câu mẫu để chấm điểm
reference_text = "I love learning English"

def similarity(a, b):
    return SequenceMatcher(None, a.lower(), b.lower()).ratio()

# nhận diện giọng nói
def recognize_speech():
    recognizer = sr.Recognizer()
    mic = sr.Microphone()

    print("🎤 Hãy nói câu tiếng Anh...")

    with mic as source:
        recognizer.adjust_for_ambient_noise(source)
        audio = recognizer.listen(source)

    try:
        text = recognizer.recognize_google(audio)
        print("📝 Bạn nói:", text)
        return text
    except:
        print("❌ Không nhận diện được")
        return ""

# chấm điểm
def score_pronunciation(user_text):
    score = similarity(user_text, reference_text) * 100
    return round(score, 2)

# chạy app
if __name__ == "__main__":
    user_text = recognize_speech()
    if user_text:
        score = score_pronunciation(user_text)
        print("🎯 Điểm phát âm:", score, "/ 100")
