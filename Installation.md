1. **Clone the Repository:**

   ```bash
   git clone https://github.com/SunthornK/ku-polls.git
   cd ku-polls
2. **Set Up a Virtual Environment:**

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`

3. **Install Dependencies:**
   
   ```bash
   pip install -r requirements.txt

5. **Apply Migrations:**
   ```bash
   python manage.py migrate

7. **Load Initial Data:**
   ```bash
   python manage.py loaddata data/polls-v3.json
   python manage.py loaddata data/users.json
