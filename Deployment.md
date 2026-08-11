<html><body>
<!--StartFragment--><html><head></head><body><h1>Server &amp; Deployment</h1>
<p>This bot runs on a self-hosted <strong>Proxmox LXC container</strong> (Debian 12), managed as a <code>systemd</code> service so it auto-restarts on crash and survives reboots.</p>
<p>This page covers hosting/ops only. For how the bot's code is structured, see the main <a>README</a>.</p>
<h2>Connecting</h2>
<pre><code class="language-bash">ssh root@192.168.0.99
cd /opt/discord-bot
</code></pre>
<h2>Deploying new code</h2>
<p>After changes are merged to <code>master</code> on GitHub:</p>
<pre><code class="language-bash">cd /opt/discord-bot
git pull
source .venv/bin/activate
pip install -r requirements.txt
systemctl restart discord-bot
</code></pre>
<ul>
<li><code>git pull</code> — pulls the latest code</li>
<li><code>pip install -r requirements.txt</code> — installs any new dependencies (safe to run even if nothing changed)</li>
<li><code>systemctl restart discord-bot</code> — restarts the bot so it picks up the new code</li>
</ul>
<h2>Checking bot status</h2>
<pre><code class="language-bash">systemctl status discord-bot
</code></pre>
<p>Look for <code>Active: active (running)</code> in green. Press <code>q</code> to exit the status view.</p>
<h2>Starting / stopping / restarting</h2>
<pre><code class="language-bash">systemctl start discord-bot     # start it
systemctl stop discord-bot      # stop it
systemctl restart discord-bot   # restart it (use after code or .env changes)
</code></pre>
<h2>Viewing live logs</h2>
<pre><code class="language-bash">journalctl -u discord-bot -f
</code></pre>
<p>Live output from the bot (prints, errors, etc.) — same as running it directly in a terminal. <code>Ctrl+C</code> stops <em>watching</em>, not the bot itself.</p>
<p>Recent logs without following live:</p>
<pre><code class="language-bash">journalctl -u discord-bot -n 50
</code></pre>
<h2>Editing environment variables</h2>
<p><code>.env</code> is gitignored and <strong>not</strong> pulled from GitHub — it must be manually kept in sync on the server whenever a new key/secret is added to the project.</p>
<pre><code class="language-bash">nano /opt/discord-bot/.env
</code></pre>
<p>Save: <code>Ctrl+O</code>, <code>Enter</code>. Exit: <code>Ctrl+X</code>.</p>
<p>Always restart after editing:</p>
<pre><code class="language-bash">systemctl restart discord-bot
</code></pre>
<p>Check what keys are currently set (without necessarily reading full values):</p>
<pre><code class="language-bash">cat /opt/discord-bot/.env
</code></pre>
<h2>Enable/disable auto-start on boot</h2>
<pre><code class="language-bash">systemctl enable discord-bot    # auto-start on reboot (currently enabled)
systemctl disable discord-bot   # stop auto-starting on reboot
</code></pre>
<h2>The systemd service file</h2>
<p>Located at <code>/etc/systemd/system/discord-bot.service</code>:</p>
<pre><code class="language-ini">[Unit]
Description=Discord Bot
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/discord-bot
ExecStart=/opt/discord-bot/.venv/bin/python main.py
Restart=on-failure
User=root

[Install]
WantedBy=multi-user.target
</code></pre>
<p>If this file is ever edited, run <code>systemctl daemon-reload</code> before restarting the service.</p>
<h2>Troubleshooting checklist</h2>

Symptom | Check
-- | --
Bot not responding at all | systemctl status discord-bot — is it even running?
Bot running but a command errors | journalctl -u discord-bot -f, then trigger the command in Discord and watch live output
API calls returning 403 | Check .env has the right key name and a valid value, then restart
API calls returning 429 | Rate limited — check the API's free tier limits, space out requests
Pushed code but nothing changed | Did you git pull and systemctl restart discord-bot?
SSH login fails with password | Check /etc/ssh/sshd_config — PermitRootLogin and PasswordAuthentication both need to be yes, then systemctl restart ssh

</body></html><!--EndFragment-->
</body>
</html>