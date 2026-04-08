# Mental Health Support Chatbot - Emotion-Aware AI
A compassionate AI chatbot designed to provide emotional support through emotion detection and empathetic responses. Built with Streamlit and machine learning.

## Features
- **Emotion Detection**: Uses machine learning to identify emotions (happy, sad, anger, anxiety, neutral) from user input
- **Empathetic Responses**: Provides supportive, context-aware responses based on detected emotions
- **Crisis Detection**: Recognizes crisis keywords and provides emergency contact information
- **User-Friendly Interface**: Simple web interface built with Streamlit

## Installation
1. Clone this repository:
```bash
git clone <repository-url>
cd mental-health-chatbot
```
2. Install dependencies:
```bash
pip install -r requirements.txt
```
3. Train the emotion detection model:
```bash
python train_model.py
```
4. Run the chatbot:
```bash
streamlit run app.py
```

## Usage
1. Open your browser to the Streamlit app URL (usually http://localhost:8501)
2. Type how you're feeling in the text input
3. The chatbot will detect your emotion and provide a supportive response

## Project Structure
- `app.py`: Main Streamlit application
- `train_model.py`: Script to train the emotion detection model
- `responses.py`: Contains empathetic responses for different emotions
- `emotions.csv`: Training data for emotion detection
- `requirements.txt`: Python dependencies
- `model/`: Directory containing the trained model

## Important Notes
⚠️ **This chatbot provides emotional support, not medical advice.**
- For crisis situations, the chatbot will display emergency contact information
- Always consult with qualified mental health professionals for serious concerns
- In India: AASRA Helpline - 91-22-27546669

## Technologies Used
- **Streamlit**: Web interface
- **Scikit-learn**: Machine learning for emotion detection
- **TF-IDF Vectorizer**: Text preprocessing
- **Logistic Regression**: Classification model
- **Joblib**: Model serialization

## Contributing
Contributions are welcome! Please feel free to submit pull requests or open issues for improvements.

## License
This project is open source. Please use responsibly and ethically.
