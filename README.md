Title of the Project: Real-Time Emotion Detection using AI

Description: The project starts by opening the webcam and capturing the user's face in real time. Each frame from the camera is analyzed using the DeepFace AI model to identify the person's facial expression. Based on the detected facial features, the system predicts the user's emotion, such as :

Happy
Sad
Angry
Neutral
Surprise
The detected emotion is then displayed on the screen along with the live camara feed. The system continues to monitor and update the emotion until the user closes the application by pressing the 'q' key.

code:


from deepface import DeepFace
import cv2

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()

    try:
        result = DeepFace.analyze(
            frame,
            actions=['emotion'],
            enforce_detection=False
        )

        emotion = result[0]['dominant_emotion']

        cv2.putText(
            frame,
            f"Emotion: {emotion}",
            (20, 50),
            cv2.FONT_HERSHEY_SIMPLEX,
            1,
            (0, 255, 0),
            2
        )

    except:
        pass

    cv2.imshow("AI Face Expression Detector", frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
