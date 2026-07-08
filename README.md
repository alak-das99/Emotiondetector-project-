Title of the Project: Real-Time Emotion Detection using AI

Description: The project starts by opening the webcam and capturing the user's face in real time. Each frame from the camera is analyzed using the DeepFace AI model to identify the person's facial expression. Based on the detected facial features, the system predicts the user's emotion, such as :

Happy
Sad
Angry
Neutral
Surprise
The detected emotion is then displayed on the screen along with the live camara feed. The system continues to monitor and update the emotion until the user closes the application by pressing the 'q' key.

code:

!pip install deepface
!pip install opencv-python
!pip install tf-keras
Collecting deepface
  Downloading deepface-0.0.100-py3-none-any.whl.metadata (33 kB)
Requirement already satisfied: requests>=2.27.1 in c:\users\somebody\anaconda3\lib\site-packages (from deepface) (2.32.5)
Requirement already satisfied: numpy>=1.14.0 in c:\users\somebody\anaconda3\lib\site-packages (from deepface) (2.3.5)
Requirement already satisfied: pandas>=0.23.4 in c:\users\somebody\anaconda3\lib\site-packages (from deepface) (2.3.3)
Collecting gdown>=3.10.1 (from deepface)
  Downloading gdown-6.1.0-py3-none-any.whl.metadata (8.3 kB)
Requirement already satisfied: tqdm>=4.30.0 in c:\users\somebody\anaconda3\lib\site-packages (from deepface) (4.67.1)
Requirement already satisfied: Pillow>=5.2.0 in c:\users\somebody\anaconda3\lib\site-packages (from deepface) (12.0.0)
Collecting opencv-python>=4.5.5.64 (from deepface)
  Downloading opencv_python-4.13.0.92-cp37-abi3-win_amd64.whl.metadata (20 kB)
Collecting tensorflow>=1.9.0 (from deepface)
  Downloading tensorflow-2.21.0-cp313-cp313-win_amd64.whl.metadata (4.5 kB)
Collecting keras>=2.2.0 (from deepface)
  Downloading keras-3.14.1-py3-none-any.whl.metadata (6.3 kB)
Requirement already satisfied: Flask>=1.1.2 in c:\users\somebody\anaconda3\lib\site-packages (from deepface) (3.1.2)
Collecting flask-cors>=4.0.1 (from deepface)
  Downloading flask_cors-6.0.5-py3-none-any.whl.metadata (5.4 kB)
Collecting mtcnn>=0.1.0 (from deepface)
  Downloading mtcnn-1.0.0-py3-none-any.whl.metadata (5.8 kB)
Collecting retina-face>=0.0.14 (from deepface)
  Downloading retina_face-0.0.18-py3-none-any.whl.metadata (8.7 kB)
Collecting fire>=0.4.0 (from deepface)
  Downloading fire-0.7.1-py3-none-any.whl.metadata (5.8 kB)
Collecting gunicorn>=20.1.0 (from deepface)
  Downloading gunicorn-26.0.0-py3-none-any.whl.metadata (5.4 kB)
Collecting lightphe>=0.0.15 (from deepface)
  Downloading lightphe-0.0.25-py3-none-any.whl.metadata (14 kB)
Collecting lightdsa>=0.0.3 (from deepface)
  Downloading lightdsa-0.0.3-py3-none-any.whl.metadata (7.3 kB)
Requirement already satisfied: python-dotenv>=1.0.1 in c:\users\somebody\anaconda3\lib\site-packages (from deepface) (1.1.0)
Collecting termcolor (from fire>=0.4.0->deepface)
  Downloading termcolor-3.3.0-py3-none-any.whl.metadata (6.5 kB)
Requirement already satisfied: blinker>=1.9.0 in c:\users\somebody\anaconda3\lib\site-packages (from Flask>=1.1.2->deepface) (1.9.0)
Requirement already satisfied: click>=8.1.3 in c:\users\somebody\anaconda3\lib\site-packages (from Flask>=1.1.2->deepface) (8.2.1)
Requirement already satisfied: itsdangerous>=2.2.0 in c:\users\somebody\anaconda3\lib\site-packages (from Flask>=1.1.2->deepface) (2.2.0)
Requirement already satisfied: jinja2>=3.1.2 in c:\users\somebody\anaconda3\lib\site-packages (from Flask>=1.1.2->deepface) (3.1.6)
Requirement already satisfied: markupsafe>=2.1.1 in c:\users\somebody\anaconda3\lib\site-packages (from Flask>=1.1.2->deepface) (3.0.2)
Requirement already satisfied: werkzeug>=3.1.0 in c:\users\somebody\anaconda3\lib\site-packages (from Flask>=1.1.2->deepface) (3.1.3)
Requirement already satisfied: colorama in c:\users\somebody\anaconda3\lib\site-packages (from click>=8.1.3->Flask>=1.1.2->deepface) (0.4.6)
Requirement already satisfied: beautifulsoup4 in c:\users\somebody\anaconda3\lib\site-packages (from gdown>=3.10.1->deepface) (4.13.5)
Requirement already satisfied: filelock in c:\users\somebody\anaconda3\lib\site-packages (from gdown>=3.10.1->deepface) (3.20.0)
Requirement already satisfied: packaging in c:\users\somebody\anaconda3\lib\site-packages (from gunicorn>=20.1.0->deepface) (25.0)
Collecting absl-py (from keras>=2.2.0->deepface)
  Downloading absl_py-2.4.0-py3-none-any.whl.metadata (3.3 kB)
Requirement already satisfied: rich in c:\users\somebody\anaconda3\lib\site-packages (from keras>=2.2.0->deepface) (14.2.0)
Collecting namex (from keras>=2.2.0->deepface)
  Downloading namex-0.1.0-py3-none-any.whl.metadata (322 bytes)
Requirement already satisfied: h5py in c:\users\somebody\anaconda3\lib\site-packages (from keras>=2.2.0->deepface) (3.15.1)
Collecting optree (from keras>=2.2.0->deepface)
  Downloading optree-0.19.1-cp313-cp313-win_amd64.whl.metadata (32 kB)
Collecting ml-dtypes (from keras>=2.2.0->deepface)
  Downloading ml_dtypes-0.5.4-cp313-cp313-win_amd64.whl.metadata (9.2 kB)
Collecting lightecc (from lightdsa>=0.0.3->deepface)
  Downloading lightecc-0.0.7-py3-none-any.whl.metadata (13 kB)
Requirement already satisfied: sympy in c:\users\somebody\anaconda3\lib\site-packages (from lightdsa>=0.0.3->deepface) (1.14.0)
Requirement already satisfied: joblib>=1.4.2 in c:\users\somebody\anaconda3\lib\site-packages (from mtcnn>=0.1.0->deepface) (1.5.2)
Requirement already satisfied: lz4>=4.3.3 in c:\users\somebody\anaconda3\lib\site-packages (from mtcnn>=0.1.0->deepface) (4.4.5)
Requirement already satisfied: python-dateutil>=2.8.2 in c:\users\somebody\anaconda3\lib\site-packages (from pandas>=0.23.4->deepface) (2.9.0.post0)
Requirement already satisfied: pytz>=2020.1 in c:\users\somebody\anaconda3\lib\site-packages (from pandas>=0.23.4->deepface) (2025.2)
Requirement already satisfied: tzdata>=2022.7 in c:\users\somebody\anaconda3\lib\site-packages (from pandas>=0.23.4->deepface) (2025.2)
Requirement already satisfied: six>=1.5 in c:\users\somebody\anaconda3\lib\site-packages (from python-dateutil>=2.8.2->pandas>=0.23.4->deepface) (1.17.0)
Requirement already satisfied: charset_normalizer<4,>=2 in c:\users\somebody\anaconda3\lib\site-packages (from requests>=2.27.1->deepface) (3.4.4)
Requirement already satisfied: idna<4,>=2.5 in c:\users\somebody\anaconda3\lib\site-packages (from requests>=2.27.1->deepface) (3.11)
Requirement already satisfied: urllib3<3,>=1.21.1 in c:\users\somebody\anaconda3\lib\site-packages (from requests>=2.27.1->deepface) (2.5.0)
Requirement already satisfied: certifi>=2017.4.17 in c:\users\somebody\anaconda3\lib\site-packages (from requests>=2.27.1->deepface) (2026.5.20)
Requirement already satisfied: mpmath<1.4,>=1.1.0 in c:\users\somebody\anaconda3\lib\site-packages (from sympy->lightdsa>=0.0.3->deepface) (1.3.0)
Collecting astunparse>=1.6.0 (from tensorflow>=1.9.0->deepface)
  Downloading astunparse-1.6.3-py2.py3-none-any.whl.metadata (4.4 kB)
Collecting flatbuffers>=25.9.23 (from tensorflow>=1.9.0->deepface)
  Downloading flatbuffers-25.12.19-py2.py3-none-any.whl.metadata (1.0 kB)
Collecting gast!=0.5.0,!=0.5.1,!=0.5.2,>=0.2.1 (from tensorflow>=1.9.0->deepface)
  Downloading gast-0.7.0-py3-none-any.whl.metadata (1.5 kB)
Collecting google_pasta>=0.1.1 (from tensorflow>=1.9.0->deepface)
  Downloading google_pasta-0.2.0-py3-none-any.whl.metadata (814 bytes)
Collecting libclang>=13.0.0 (from tensorflow>=1.9.0->deepface)
  Downloading libclang-18.1.1-py2.py3-none-win_amd64.whl.metadata (5.3 kB)
Collecting opt_einsum>=2.3.2 (from tensorflow>=1.9.0->deepface)
  Downloading opt_einsum-3.4.0-py3-none-any.whl.metadata (6.3 kB)
Collecting protobuf<8.0.0,>=6.31.1 (from tensorflow>=1.9.0->deepface)
  Downloading protobuf-7.35.1-cp310-abi3-win_amd64.whl.metadata (595 bytes)
Requirement already satisfied: setuptools in c:\users\somebody\anaconda3\lib\site-packages (from tensorflow>=1.9.0->deepface) (80.9.0)
Requirement already satisfied: typing_extensions>=3.6.6 in c:\users\somebody\anaconda3\lib\site-packages (from tensorflow>=1.9.0->deepface) (4.15.0)
Requirement already satisfied: wrapt>=1.11.0 in c:\users\somebody\anaconda3\lib\site-packages (from tensorflow>=1.9.0->deepface) (1.17.0)
Collecting grpcio<2.0,>=1.24.3 (from tensorflow>=1.9.0->deepface)
  Downloading grpcio-1.81.1-cp313-cp313-win_amd64.whl.metadata (3.8 kB)
Collecting h5py (from keras>=2.2.0->deepface)
  Downloading h5py-3.14.0-cp313-cp313-win_amd64.whl.metadata (2.7 kB)
Requirement already satisfied: wheel<1.0,>=0.23.0 in c:\users\somebody\anaconda3\lib\site-packages (from astunparse>=1.6.0->tensorflow>=1.9.0->deepface) (0.45.1)
Requirement already satisfied: soupsieve>1.2 in c:\users\somebody\anaconda3\lib\site-packages (from beautifulsoup4->gdown>=3.10.1->deepface) (2.5)
Requirement already satisfied: PySocks!=1.5.7,>=1.5.6 in c:\users\somebody\anaconda3\lib\site-packages (from requests[socks]->gdown>=3.10.1->deepface) (1.7.1)
Requirement already satisfied: markdown-it-py>=2.2.0 in c:\users\somebody\anaconda3\lib\site-packages (from rich->keras>=2.2.0->deepface) (2.2.0)
Requirement already satisfied: pygments<3.0.0,>=2.13.0 in c:\users\somebody\anaconda3\lib\site-packages (from rich->keras>=2.2.0->deepface) (2.19.2)
Requirement already satisfied: mdurl~=0.1 in c:\users\somebody\anaconda3\lib\site-packages (from markdown-it-py>=2.2.0->rich->keras>=2.2.0->deepface) (0.1.2)
Downloading deepface-0.0.100-py3-none-any.whl (170 kB)
Downloading fire-0.7.1-py3-none-any.whl (115 kB)
Downloading flask_cors-6.0.5-py3-none-any.whl (16 kB)
Downloading gdown-6.1.0-py3-none-any.whl (19 kB)
Downloading gunicorn-26.0.0-py3-none-any.whl (212 kB)
Downloading keras-3.14.1-py3-none-any.whl (1.6 MB)
   ---------------------------------------- 0.0/1.6 MB ? eta -:--:--
   ------ --------------------------------- 0.3/1.6 MB ? eta -:--:--
   ------------ --------------------------- 0.5/1.6 MB 2.0 MB/s eta 0:00:01
   ------------------- -------------------- 0.8/1.6 MB 1.6 MB/s eta 0:00:01
   -------------------------------- ------- 1.3/1.6 MB 1.7 MB/s eta 0:00:01
   ---------------------------------------- 1.6/1.6 MB 1.5 MB/s  0:00:01
Downloading lightdsa-0.0.3-py3-none-any.whl (17 kB)
Downloading lightphe-0.0.25-py3-none-any.whl (70 kB)
Downloading lightecc-0.0.7-py3-none-any.whl (51 kB)
Downloading mtcnn-1.0.0-py3-none-any.whl (1.9 MB)
   ---------------------------------------- 0.0/1.9 MB ? eta -:--:--
   ----- ---------------------------------- 0.3/1.9 MB ? eta -:--:--
   ----------- ---------------------------- 0.5/1.9 MB 2.0 MB/s eta 0:00:01
   ---------------------- ----------------- 1.0/1.9 MB 1.9 MB/s eta 0:00:01
   ---------------------- ----------------- 1.0/1.9 MB 1.9 MB/s eta 0:00:01
   --------------------------------- ------ 1.6/1.9 MB 1.5 MB/s eta 0:00:01
   --------------------------------- ------ 1.6/1.9 MB 1.5 MB/s eta 0:00:01
   ---------------------------------------- 1.9/1.9 MB 1.3 MB/s  0:00:01
Downloading opencv_python-4.13.0.92-cp37-abi3-win_amd64.whl (40.2 MB)
   ---------------------------------------- 0.0/40.2 MB ? eta -:--:--
   ---------------------------------------- 0.3/40.2 MB ? eta -:--:--
    --------------------------------------- 0.8/40.2 MB 2.0 MB/s eta 0:00:21
   - -------------------------------------- 1.0/40.2 MB 2.1 MB/s eta 0:00:19
   - -------------------------------------- 1.6/40.2 MB 2.1 MB/s eta 0:00:19
   -- ------------------------------------- 2.1/40.2 MB 2.0 MB/s eta 0:00:19
   -- ------------------------------------- 2.4/40.2 MB 1.9 MB/s eta 0:00:20
   -- ------------------------------------- 2.6/40.2 MB 1.8 MB/s eta 0:00:21
   --- ------------------------------------ 3.1/40.2 MB 1.9 MB/s eta 0:00:20
   --- ------------------------------------ 3.7/40.2 MB 1.9 MB/s eta 0:00:20
   --- ------------------------------------ 3.9/40.2 MB 1.9 MB/s eta 0:00:20
   ---- ----------------------------------- 4.7/40.2 MB 2.0 MB/s eta 0:00:18
   ---- ----------------------------------- 5.0/40.2 MB 1.9 MB/s eta 0:00:19
   ----- ---------------------------------- 5.2/40.2 MB 1.9 MB/s eta 0:00:19
   ----- ---------------------------------- 5.8/40.2 MB 1.9 MB/s eta 0:00:18
   ------ --------------------------------- 6.3/40.2 MB 2.0 MB/s eta 0:00:18
   ------ --------------------------------- 6.8/40.2 MB 2.0 MB/s eta 0:00:17
   ------- -------------------------------- 7.6/40.2 MB 2.1 MB/s eta 0:00:16
   -------- ------------------------------- 8.1/40.2 MB 2.1 MB/s eta 0:00:16
   -------- ------------------------------- 8.1/40.2 MB 2.1 MB/s eta 0:00:16
   -------- ------------------------------- 8.9/40.2 MB 2.1 MB/s eta 0:00:16
   --------- ------------------------------ 9.4/40.2 MB 2.1 MB/s eta 0:00:15
   --------- ------------------------------ 10.0/40.2 MB 2.1 MB/s eta 0:00:15
   ---------- ----------------------------- 10.5/40.2 MB 2.1 MB/s eta 0:00:14
   ---------- ----------------------------- 11.0/40.2 MB 2.2 MB/s eta 0:00:14
   ----------- ---------------------------- 11.3/40.2 MB 2.2 MB/s eta 0:00:14
   ----------- ---------------------------- 11.5/40.2 MB 2.1 MB/s eta 0:00:14
   ------------ --------------------------- 12.3/40.2 MB 2.1 MB/s eta 0:00:14
   ------------ --------------------------- 12.8/40.2 MB 2.2 MB/s eta 0:00:13
   ------------- -------------------------- 13.4/40.2 MB 2.2 MB/s eta 0:00:13
   ------------- -------------------------- 13.9/40.2 MB 2.2 MB/s eta 0:00:13
   -------------- ------------------------- 14.4/40.2 MB 2.2 MB/s eta 0:00:12
   -------------- ------------------------- 14.7/40.2 MB 2.2 MB/s eta 0:00:12
   --------------- ------------------------ 15.2/40.2 MB 2.2 MB/s eta 0:00:12
   --------------- ------------------------ 15.7/40.2 MB 2.2 MB/s eta 0:00:12
   ---------------- ----------------------- 16.3/40.2 MB 2.2 MB/s eta 0:00:11
   ---------------- ----------------------- 17.0/40.2 MB 2.2 MB/s eta 0:00:11
   ----------------- ---------------------- 17.6/40.2 MB 2.2 MB/s eta 0:00:11
   ----------------- ---------------------- 17.8/40.2 MB 2.2 MB/s eta 0:00:11
   ------------------ --------------------- 18.4/40.2 MB 2.2 MB/s eta 0:00:10
   ------------------ --------------------- 18.6/40.2 MB 2.2 MB/s eta 0:00:10
   ------------------- -------------------- 19.4/40.2 MB 2.2 MB/s eta 0:00:10
   ------------------- -------------------- 19.9/40.2 MB 2.2 MB/s eta 0:00:10
   -------------------- ------------------- 20.4/40.2 MB 2.2 MB/s eta 0:00:09
   -------------------- ------------------- 21.0/40.2 MB 2.2 MB/s eta 0:00:09
   --------------------- ------------------ 21.2/40.2 MB 2.2 MB/s eta 0:00:09
   --------------------- ------------------ 21.5/40.2 MB 2.2 MB/s eta 0:00:09
   --------------------- ------------------ 21.5/40.2 MB 2.2 MB/s eta 0:00:09
   --------------------- ------------------ 21.8/40.2 MB 2.1 MB/s eta 0:00:09
   --------------------- ------------------ 22.0/40.2 MB 2.1 MB/s eta 0:00:09
   ---------------------- ----------------- 22.3/40.2 MB 2.1 MB/s eta 0:00:09
   ---------------------- ----------------- 22.3/40.2 MB 2.1 MB/s eta 0:00:09
   ---------------------- ----------------- 22.3/40.2 MB 2.1 MB/s eta 0:00:09
   ---------------------- ----------------- 22.5/40.2 MB 2.0 MB/s eta 0:00:09
   ---------------------- ----------------- 22.8/40.2 MB 2.0 MB/s eta 0:00:09
   ---------------------- ----------------- 23.1/40.2 MB 2.0 MB/s eta 0:00:09
   ----------------------- ---------------- 23.3/40.2 MB 2.0 MB/s eta 0:00:09
   ----------------------- ---------------- 23.3/40.2 MB 2.0 MB/s eta 0:00:09
   ----------------------- ---------------- 23.3/40.2 MB 2.0 MB/s eta 0:00:09
   ----------------------- ---------------- 23.6/40.2 MB 1.9 MB/s eta 0:00:09
   ----------------------- ---------------- 23.6/40.2 MB 1.9 MB/s eta 0:00:09
   ----------------------- ---------------- 23.9/40.2 MB 1.8 MB/s eta 0:00:09
   ----------------------- ---------------- 24.1/40.2 MB 1.8 MB/s eta 0:00:09
   ------------------------ --------------- 24.4/40.2 MB 1.8 MB/s eta 0:00:09
   ------------------------ --------------- 24.4/40.2 MB 1.8 MB/s eta 0:00:09
   ------------------------ --------------- 24.4/40.2 MB 1.8 MB/s eta 0:00:09
   ------------------------ --------------- 24.6/40.2 MB 1.7 MB/s eta 0:00:09
   ------------------------ --------------- 24.6/40.2 MB 1.7 MB/s eta 0:00:09
   ------------------------ --------------- 24.9/40.2 MB 1.7 MB/s eta 0:00:09
   ------------------------- -------------- 25.2/40.2 MB 1.7 MB/s eta 0:00:09
   ------------------------- -------------- 25.4/40.2 MB 1.7 MB/s eta 0:00:09
   ------------------------- -------------- 25.4/40.2 MB 1.7 MB/s eta 0:00:09
   ------------------------- -------------- 25.7/40.2 MB 1.7 MB/s eta 0:00:09
   ------------------------- -------------- 25.7/40.2 MB 1.7 MB/s eta 0:00:09
   ------------------------- -------------- 26.0/40.2 MB 1.6 MB/s eta 0:00:09
   ------------------------- -------------- 26.0/40.2 MB 1.6 MB/s eta 0:00:09
   -------------------------- ------------- 26.5/40.2 MB 1.6 MB/s eta 0:00:09
   -------------------------- ------------- 26.5/40.2 MB 1.6 MB/s eta 0:00:09
   -------------------------- ------------- 26.5/40.2 MB 1.6 MB/s eta 0:00:09
   -------------------------- ------------- 26.7/40.2 MB 1.6 MB/s eta 0:00:09
   -------------------------- ------------- 27.0/40.2 MB 1.6 MB/s eta 0:00:09
   -------------------------- ------------- 27.0/40.2 MB 1.6 MB/s eta 0:00:09
   --------------------------- ------------ 27.3/40.2 MB 1.6 MB/s eta 0:00:09
   --------------------------- ------------ 27.5/40.2 MB 1.6 MB/s eta 0:00:09
   --------------------------- ------------ 27.5/40.2 MB 1.6 MB/s eta 0:00:09
   --------------------------- ------------ 27.8/40.2 MB 1.5 MB/s eta 0:00:09
   --------------------------- ------------ 27.8/40.2 MB 1.5 MB/s eta 0:00:09
   --------------------------- ------------ 28.0/40.2 MB 1.5 MB/s eta 0:00:09
   ---------------------------- ----------- 28.3/40.2 MB 1.5 MB/s eta 0:00:08
   ---------------------------- ----------- 28.6/40.2 MB 1.5 MB/s eta 0:00:08
   ---------------------------- ----------- 28.6/40.2 MB 1.5 MB/s eta 0:00:08
   ---------------------------- ----------- 28.8/40.2 MB 1.5 MB/s eta 0:00:08
   ---------------------------- ----------- 29.1/40.2 MB 1.5 MB/s eta 0:00:08
   ----------------------------- ---------- 29.6/40.2 MB 1.5 MB/s eta 0:00:08
   ------------------------------ --------- 30.4/40.2 MB 1.5 MB/s eta 0:00:07
   ------------------------------ --------- 30.9/40.2 MB 1.5 MB/s eta 0:00:07
   ------------------------------- -------- 31.5/40.2 MB 1.5 MB/s eta 0:00:06
   ------------------------------- -------- 31.7/40.2 MB 1.5 MB/s eta 0:00:06
   -------------------------------- ------- 32.2/40.2 MB 1.5 MB/s eta 0:00:06
   -------------------------------- ------- 32.8/40.2 MB 1.5 MB/s eta 0:00:05
   -------------------------------- ------- 33.0/40.2 MB 1.5 MB/s eta 0:00:05
   --------------------------------- ------ 33.6/40.2 MB 1.5 MB/s eta 0:00:05
   ---------------------------------- ----- 34.3/40.2 MB 1.6 MB/s eta 0:00:04
   ---------------------------------- ----- 34.6/40.2 MB 1.6 MB/s eta 0:00:04
   ---------------------------------- ----- 34.9/40.2 MB 1.6 MB/s eta 0:00:04
   ----------------------------------- ---- 35.7/40.2 MB 1.6 MB/s eta 0:00:03
   ----------------------------------- ---- 35.9/40.2 MB 1.6 MB/s eta 0:00:03
   ------------------------------------ --- 36.4/40.2 MB 1.6 MB/s eta 0:00:03
   ------------------------------------ --- 37.0/40.2 MB 1.6 MB/s eta 0:00:03
   ------------------------------------- -- 37.7/40.2 MB 1.6 MB/s eta 0:00:02
   ------------------------------------- -- 38.0/40.2 MB 1.6 MB/s eta 0:00:02
   -------------------------------------- - 38.3/40.2 MB 1.6 MB/s eta 0:00:02
   -------------------------------------- - 38.8/40.2 MB 1.6 MB/s eta 0:00:01
   ---------------------------------------  39.3/40.2 MB 1.6 MB/s eta 0:00:01
   ---------------------------------------  40.1/40.2 MB 1.6 MB/s eta 0:00:01
   ---------------------------------------- 40.2/40.2 MB 1.6 MB/s  0:00:24
Downloading retina_face-0.0.18-py3-none-any.whl (24 kB)
Downloading t
