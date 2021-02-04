# Second step

The next step is to turn script #0 into a daemon ( 😈 ) that:

1. Wakes up periodically
1. Searches for any HTML files in the relevant directory
1. Runs the `screenshot_parse.py` program
1. Spits the text into a working buffer
1. Deletes the HTML file

This will remove several manual steps and start the evolution towards creating a **pipeline** process, rather than a one-time script run.
