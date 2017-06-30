Remote into the server

Run the command `python3 updateThorium.py`

Let it do it's thing. If it fails, run `sudo cp /var/www/html/thorium/scripts/updateThorium.py /home/administrator`, then run `python3 updateThorium.py` again.

When you're happy everything works (check your server's thorium page) update the pi's with

`python3 script.py export all`

Let that do it's thing

Done