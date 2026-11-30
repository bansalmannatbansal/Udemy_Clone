# Udemy Clone – Django Web Application

## Project Objective
To build a multi-page website with Django that uses URL routing, views, templates with
inheritance, static files and form handling. All pages are connected through navigation,
and the site has working Login and Sign Up pages.

## Website Theme / Reference
An online learning portal inspired by [Udemy](https://www.udemy.com/). The layout, colours and
structure follow Udemy's landing page, course listing and course details pages. The branding
("Udemy Clone") and text were written for this project. Photos are free stock images from
[Pexels](https://www.pexels.com/license/), which allows free use without attribution;
no images or logos were copied from Udemy. It is a college project and is
not affiliated with Udemy.

## Features and Page Descriptions
| Page | URL | Description |
|------|-----|-------------|
| Home | `/` | Hero banner, search bar, top categories, featured course cards, a trusted-by company strip, learner testimonials, career paths, popular skills, a step-by-step learning path and a sign-up banner. Company names and testimonials are fictional sample content. |
| Courses | `/courses/` | Lists all courses. Can be filtered by category (`?category=design`) or searched (`?q=python`). |
| Course Detail | `/courses/<slug>/` | Course title, description, rating, price, what you'll learn and related courses. Example: `/courses/python-bootcamp/` |
| Pricing | `/pricing/` | "Choose a plan for success": Personal, Team and Enterprise plan cards. Every plan button opens the Sign Up page. |
| Login | `/login/` | Email and password form, with a link to Sign Up and back to Home. |
| Sign Up | `/signup/` | Full name, email, password and confirm password, with a link to Login and back to Home. |

**Common header (every page):** logo/site name (links to Home), search bar, Home, Courses, Pricing, Log in and Sign up.
After logging in, it shows "Hi, (user's name)" and a Log out button.
**Common footer (every page):** built like Udemy's two-band footer. The top band, "Explore top skills and certifications", lists every category and its courses. The bottom band has About, Discover (Home, All courses, Plans and Pricing) and Your Account (Log in, Sign up) columns, then the logo and a copyright line.

### Login and Sign Up (Django authentication)
- Both forms are plain HTML forms that use `POST` and include `{% csrf_token %}`.
- Validation happens on the server in `views.py`, by reading `request.POST` and checking each value with `if` statements:
  - required fields cannot be empty
  - email format is checked
  - an email cannot be registered twice
  - password and confirm password must match
  - the password must pass Django's built-in password validators (`validate_password()`): not too short, not too common, not entirely numeric, not too similar to the user's details
- Accounts are created with Django's built-in `User` model through `create_user()`, so passwords are **hashed**, never stored as plain text.
- Login uses `authenticate()` and `login()`; logout uses `logout()`.
- Success and error messages are shown with Django's messages framework.

### Database models
- `Category` and `Course` models in `website/models.py`; each course belongs to a category (`ForeignKey`).
- Starting data (4 categories, 8 courses) is in `website/fixtures/courses.json` and is loaded with `loaddata`.
- Both models are registered in `admin.py`, so courses can be added or edited at `/admin/`.

## Navigation Flow
```
Home ──(category card / course card / "Explore courses" / search)──► Courses
Courses ──(click a course card)──► Course Detail
Course Detail ──(breadcrumb / related course cards)──► Home, Courses, other Course Detail pages
Header ──► Pricing ──(any plan button)──► Sign Up
Header ──► Log in ──("Create an account")──► Sign Up ──("Already have an account? Log in")──► Log in
Every page ──(logo or "Home" link)──► Home
```

## Technologies Used
- Python 3
- Django 6.1 (URL routing, views, templates, static files, models, authentication, messages)
- HTML5 and CSS3 (Flexbox, Grid, media queries for mobile)
- SQLite (Django's default database, stores courses, categories and user accounts)

## Django Project Structure
```
Udemy clone/
├── manage.py
├── requirements.txt
├── README.md
├── udemy_clone/              # Project configuration
│   ├── settings.py
│   └── urls.py
└── website/                  # Django app
    ├── views.py              # Page views (courses read from the database) + pricing plans
    ├── urls.py               # URL patterns with names
    ├── models.py             # Category and Course models
    ├── admin.py              # Registers the models in Django admin
    ├── tests.py              # Django default
    ├── migrations/           # 0001_initial.py creates the Category and Course tables
    ├── fixtures/courses.json # Starting categories and courses
    ├── templates/
    │   ├── base.html          # shared header + footer
    │   ├── home.html
    │   ├── courses.html
    │   ├── course_detail.html
    │   ├── course_card.html   # reusable course card
    │   ├── pricing.html
    │   ├── login.html
    │   └── signup.html
    └── static/
        ├── css/               # one CSS file per template
        │   ├── base.css           # shared styles: colours, header, buttons, footer
        │   ├── home.css
        │   ├── courses.css
        │   ├── course_detail.css
        │   ├── course_card.css
        │   ├── pricing.css
        │   ├── login.css
        │   └── signup.css
        └── images/            # banner, category, course, career and login photos (JPG)
```

## How to Run the Project
```bash
# 1. Go to the project folder
cd "Udemy clone"

# 2. Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

# 3. Install Django
pip install -r requirements.txt

# 4. Create the database tables
python manage.py migrate

# 5. Load the categories and courses
python manage.py loaddata courses

# 6. Start the server
python manage.py runserver
```
Open **http://127.0.0.1:8000/** in your browser.

**Optional – Django admin:** run `python manage.py createsuperuser`, then log in at http://127.0.0.1:8000/admin/ to manage courses and categories.

**Secret key:** `settings.py` reads `SECRET_KEY` from the `DJANGO_SECRET_KEY` environment variable, so no real key is stored in the code.
The fallback value is only for running locally. To set your own key:
```bash
export DJANGO_SECRET_KEY="any-long-random-text"      # Windows: set DJANGO_SECRET_KEY=any-long-random-text
```

## Screenshots

### Home Page
![Home page – hero banner and top categories](screenshots/01-home-hero.png)
![Home page – featured courses and trusted-by strip](screenshots/02-home-featured-courses.png)
![Home page – learner testimonials](screenshots/03-home-testimonials.png)
![Home page – career paths and popular skills](screenshots/04-home-career-paths.png)
![Home page – footer](screenshots/05-home-footer.png)

### Courses Page
![Courses page – all courses with category filters](screenshots/06-courses.png)
![Courses page – footer](screenshots/07-courses-footer.png)

### Pricing Page
![Pricing page – choose a plan for success](screenshots/08-pricing.png)
![Pricing page – plan features](screenshots/09-pricing-plans.png)
![Pricing page – footer](screenshots/10-pricing-footer.png)

### Login Page
![Login page](screenshots/11-login.png)

### Sign Up Page
![Sign up page](screenshots/12-signup.png)

## Known Limitations / Future Improvements
- Pricing plans are display-only; subscriptions and payments are not implemented.
- Enrolling in courses, payments, video lectures and a shopping cart are not implemented.
- There is no "forgot password" or email verification.
- `DEBUG = True` is for local development only.
- Company names and testimonials on the Home page are fictional sample content.
- Future work: user dashboards, course enrolment and course reviews.
