# SNOW BEAR GENERATOR

A simple python script to send an email with an image 
of a certain white bear in the style of a famous artwork or poster.
An llm was used to generate a starter list of 100 artworks to use as style references,
which are stored in the artworks array in icebear.py. The array is indexed
as the number of days since a target date, which is currently April 29, 2025. 

It will loop after 100 days, and start again from the first artwork. If you wish 
to add more artworks to the list, you can do so by adding them to the artworks array,
and if you wish to change the current 'index', you can change the target_date variable.


# ENVIRONMENT VARIABLES
The script uses the openai API to generate the image, and the Mailgun API to send the email.

The following environment variables are required:
- OPENAI_API_KEY
- MAILGUN_API_KEY
- MAILGUN_DOMAIN
- MAILGUN_FROM
- MAILGUN_TO
- MAILGUN_TO_NAME
- MAILGUN_CC_EMAILS (optional) - a comma separated list of email addresses to cc the email to
- GOOGLE_SEARCH_API_KEY (for the google custom search API, icebear-selfgen-image.py)
- GOOGLE_SEARCH_ENGINE_ID (for the google custom search API, icebear-selfgen-image.py)

# ANIMATED GIF WITH GOOGLE VEO

`--gif` normally animates the bear by having the OpenAI image model redraw him into a few
keyframes. With `--gif-engine veo` (or `ICEBEAR_GIF_ENGINE=veo` in `.env`), Google Veo animates
the finished still into a short video instead; ffmpeg crops it and turns it into the GIF, and
the MP4 is attached to the email too.

Veo runs on Vertex AI (the Gemini API's Veo previews were shut down in October 2026), so it needs:
- `VEO_VERTEX_PROJECT` (or `GEMINI_VERTEX_PROJECT`): a Google Cloud project with Vertex AI enabled
- `gcloud auth application-default login` on the machine that runs the script
- ffmpeg (`brew install ffmpeg`)

Optional: `VEO_MODEL` (default `veo-3.1-fast-generate-001`; `veo-3.1-generate-001` is better
and costs more), `VEO_SECONDS` (4, 6 or 8; billed per second), `VEO_LOOP=0` to not ask Veo
to end on the starting frame, `VEO_GIF_WIDTH`, `VEO_GIF_FPS`.

To try it on an image you already have, without searching or sending email:
```
python icebear-gen-image-assisted.py --env .env --gif-engine veo --animate-only media/pid-123/some-bear.jpg
```

# RUNNING LOCALLY

to run the script locally, you can use the following command:
first create a virtual environment and install the requirements:
```
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```
then run the script:    
```
python icebear.py
```

# RUNNING AS A CRON JOB 

here is a bash command for running the script:

```
#!/bin/bash

# Go to the project directory (replace with your absolute path)
cd ~/github/snowbearGenerator

# Activate virtual environment
source .venv/bin/activate

# Run the script
python icebear.py

# Deactivate virtual environment
deactivate
``` 

then add the following to your crontab:
```
0 9 * * * PATHTO/run_icebear.sh >> PATHTO/snowbearGenerator/icebear.log 2>&1
```


