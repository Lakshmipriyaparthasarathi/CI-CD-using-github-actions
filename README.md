🎬 Movie Seat Booking

Pick a movie. Pick your seats. Done.

A small web page where you choose a movie and tap seats to book them. Every time I push new code, a robot (GitHub Actions) updates the hosting automatically.

✨ What You Can Do

- Choose a movie: GOAT, RRR or Transformers
- See which seats are free and which are taken
- Click a free seat to select it
- Press "Book Selected Seats" to confirm

🟧 Orange seats are already booked.

🧰 Built With

| Tool | Why I used it |
|---|---|
| HTML | The page structure |
| CSS | Colors and layout |
| JavaScript | Seat selection |
| GitHub Actions | Auto-deploy on every push |
| AWS S3 | Hosting the website |

🤖 How the Auto-Deploy Works

    Edit code → git push → GitHub Actions runs → Files go to S3

No manual uploading needed.

💻 Run It on Your Computer

1. Download or clone this repo
2. Double-click `index.html`

That's it. No install needed.

📚 What I Learned

- How CI/CD pipelines work
- How to keep AWS keys safe using GitHub Secrets
- How to host a static website on S3
- How to fix real pipeline errors (like missing credentials)

👩‍💻 Made By

LAKSHMI PRIYA
GitHub: [@Lakshmipriyaparthasarathi](https://github.com/Lakshmipriyaparthasarathi)
