# Phone nundi Laptop control: MCP Video Script

Voice-over: Telugu + English mix. Tone: tech friend la, fast and sharp.

## 1. Title options

1. **ChatGPT tho mee Laptop ni control cheyochu! (Phone nundi, FREE)**
2. **Phone lo "Open YouTube" ante Laptop lo open avthundi 🤯 | MCP Explained**
3. **Nenu Phone nundi Laptop ni hack chesanu... kani idi legal! 😎**

Suggestion: Title 2 best. Reason: "Open YouTube" ane chinna example curiosity ni peduthundi, emoji tho click vasthundi. Thumbnail ippudu vaddu, script tarvata chuddam.

## 2. Requirements (video lo mundu cheppu)

- Laptop: Windows or Mac
- Python 3.10 or above ([python.org](https://python.org) nundi install). Windows lo install chesetappudu **"Add Python to PATH"** tick cheyyi
- Internet
- Free ngrok account ([ngrok.com](https://ngrok.com))
- ChatGPT or Gemini app, MCP connector option unna account tho

**Note:** Check cheyyi: `python --version` (Mac lo `python3 --version`)

## 3. Step by step commands

### Step 1: Folder + Environment

**Windows (CMD):**

```bash
cd %USERPROFILE%\Downloads
mkdir mcp-browser
cd mcp-browser
python -m venv .venv
.venv\Scripts\activate
```

**Mac / Linux (Terminal):**

```bash
cd ~/Downloads
mkdir mcp-browser
cd mcp-browser
python3 -m venv .venv
source .venv/bin/activate
```

> ⚠️ Note: `.venv` ki mundu **dot** undali. Dot marchipothe error vasthundi. Activate ayyaka line mundu `(.venv)` kanipisthe correct.

### Step 2: MCP install

```bash
pip install "mcp[cli]"
```

> ⚠️ Note: Version error vasthe, mee system lo edi work ayyindo aa version pin cheyyi (example: `pip install "mcp[cli]==1.9.4"`) leda `pip install --upgrade mcp`.

### Step 3: server.py create cheyyi

Windows: 

```bash
type nul > server.py && notepad server.py
```
Mac: ```nano server.py```

(leda VS Code lo open chesi paste cheyyi). Ee code motham paste cheyyi:

```python

import webbrowser
from urllib.parse import urlparse, quote_plus

from mcp.server.mcpserver import MCPServer


# Initialize MCP SDK v2 server
mcp = MCPServer(
    name="browser-opener",
    instructions="Open websites and search YouTube in the local browser.",
    version="1.0.0"
)


@mcp.tool()
def open_url(url: str) -> str:
    """
    Open any website in the default browser on this computer.
    Examples: youtube.com, web.whatsapp.com, google.com
    """

    url = url.strip()

    if not url:
        return "Error: URL cannot be empty."

    if not url.startswith(("http://", "https://")):
        url = "https://" + url

    try:
        parsed = urlparse(url)

        if (
            parsed.scheme not in ("http", "https")
            or not parsed.hostname
            or parsed.username
            or parsed.password
        ):
            return "Error: Invalid URL."

        if not webbrowser.open(url, new=2):
            return "Error: Could not open browser."

        return f"Successfully opened: {url}"

    except Exception as e:
        return f"Error opening website: {e}"


@mcp.tool()
def youtube_search(query: str) -> str:
    """
    Search YouTube for a query and open the results in the browser.
    Examples: Python tutorials, SVSG Tech, AI news
    """

    query = query.strip()

    if not query:
        return "Error: Search query cannot be empty."

    url = (
        "https://www.youtube.com/results?search_query="
        + quote_plus(query)
    )

    try:
        if not webbrowser.open(url, new=2):
            return "Error: Could not open YouTube."

        return f"Successfully opened YouTube search: {query}"

    except Exception as e:
        return f"Error searching YouTube: {e}"


if __name__ == "__main__":
    print("Starting Browser Opener MCP Server...")
    print("Transport: Streamable HTTP")
    print("Endpoint: http://127.0.0.1:8000/mcp")

    mcp.run(
        transport="streamable-http",
        host="127.0.0.1",
        port=8000
    )

```

Save cheyyi. (Notepad: Ctrl+S | nano: Ctrl+O, Enter, Ctrl+X)

### Step 4: Server run

```bash
python server.py
```

Mac lo `python3 server.py`. Ee terminal **close cheyyakudadu**, background lo run avthune undali. Server `http://localhost:8000/mcp` lo run avthundi.

### Step 5: ngrok install

**Windows:** Microsoft Store lo "ngrok" search chesi install cheyyi, leda CMD lo:

```bash
winget install ngrok.ngrok
```

**Mac:**

```bash
brew install ngrok
```

### Step 6: ngrok login (okka sari matrame)

1. ngrok.com lo sign up / login avvu
2. Dashboard lo **Your Authtoken** copy cheyyi
3. **Kotha CMD window** open chesi:

```bash
ngrok config add-authtoken YOUR_TOKEN_HERE
```

### Step 7: Tunnel start

Same kotha window lo:

```bash
ngrok http 8000
```

Edo ila kanipisthundi: `Forwarding https://abcd-1234.ngrok-free.app -> http://localhost:8000`

### Step 8: Final URL

Forwarding URL tisukoni last lo **/mcp** add cheyyi:

```
https://abcd-1234.ngrok-free.app/mcp
```

> ⚠️ Note: `/mcp` marchipothe connect avvadu. Free ngrok URL prathi restart ki marathundi, appudu app lo kotha URL paste cheyyali.

### Step 9: ChatGPT lo connect

1. ChatGPT open chesi **Settings → Connectors** ki vellu
2. Custom MCP connector add option kosam **Developer mode** on cheyyali. Ee option beta, mee account/plan batti kanipinchakapovachu. Check chesukoni video lo cheppu
3. **Add custom connector / MCP server** click chesi, name ivvu, URL paste cheyyi (https://.../mcp)
4. Authentication: **No auth**
5. Save chesi, new chat lo connector enable cheyyi

### Step 10: Gemini lo connect

1. Gemini lo **Settings → Connectors / Extensions** (ikkada peru mee version batti marachu) open cheyyi
2. **Connect to MCP server** option chusi, same URL paste cheyyi
3. Save

> ⚠️ Note: Rendu apps ki same URL work avthundi. Window pakka pakkane petti, rendu lo okesari add cheyyochu.

### Step 11: Test

Chat lo: **"Open YouTube"**, **"Open WhatsApp"**, **"Open YouTube search for SVSG Tech"**. Laptop lo browser open ayithe success ✅

### Phone nundi

Same account lo ChatGPT/Gemini app phone lo open cheyyi. Connector account ki link ayyi untundi, so phone lo "Open YouTube" ante **Laptop lo** open avthundi.

> ⚠️ Note: Browser open ayyedi server run avthunna **laptop lo**, phone lo kaadu. Laptop on lo undali, CMD windows rendu close cheyyakudadu.

## 4. Security note (must cheppali)

ngrok URL public. Aa URL telisina evarina mee laptop lo website open cheyyagalaru. So URL evariki share cheyyakandi, video lo chupinchetappudu **blur cheyyi**, aipoyaka ngrok stop cheyyi (Ctrl+C), mariyu video lo chupinchina URL ni delete/regenerate cheyyi.

## 5. Production / Deployment

Laptop off ayithe ngrok setup apesthundi. 24/7 kavali anthe cloud server lo deploy cheyyali:

- **VPS** (AWS EC2, DigitalOcean, Hetzner): server.py run chesi, Nginx + HTTPS (Let's Encrypt) set cheyyali
- **Railway / Render**: GitHub repo connect chesthe easy deploy
- **Important:** cloud server lo `webbrowser.open` pani cheyyadu, endukante browser aa server lo untundi, mee laptop lo kaadu. Cloud ki **kotha tools** rayali (API calls, file read, search, etc.). Laptop control kavali anthe ngrok leda **Cloudflare Tunnel** (free, fixed URL) best
- **Auth add cheyyali**: API key leda OAuth, public URL ki tappanisari

Next episode ideas: folder read tool, laptop lo app open, screenshot tool.

## 6. Video Script (Tenglish voice-over)

### 🎬 HOOK (0:00 to 0:25)

*(Screen: phone screen recording, ChatGPT open)*

"Mee daily vaade ChatGPT tho mee laptop ni control cheyochu ante nammutara? 🤔

Ikkada chudandi. Na phone lo **'Open YouTube'** ani kottanu... Enter.

*(Laptop footage: YouTube open avthundi)*

Adi chudandi! Laptop lo YouTube **automatic ga** open ayyindi. Inka **'Open WhatsApp'**...

*(WhatsApp web opens)*

Inka **'Open YouTube, search for SVSG Tech'**...

*(Channel results open)*

Boom 💥 Naa channel ye open ayyindi. Idi magic kaadu, **MCP**. Subscription kuda avasaram ledu, setup motham FREE. Ee video lo zero nundi step by step chupisthanu. Last varaku undandi, chivarlo oka surprise undi."

### 🎬 INTRO: MCP ante enti? (0:25 to 1:00)

"MCP ante **Model Context Protocol**. Simple ga cheppali ante, AI ki oka USB port la. USB port pettthe mouse, keyboard, pendrive anni connect ayyinattu, MCP tho AI ki mee tools connect chesthe, adi vaatini vaadagalaru.

Mana plan simple: Laptop lo chinna server run chestham. Adi ngrok tho internet ki connect chestham. ChatGPT ki a link istham. Ippudu ChatGPT 'open youtube' ane ante, aa server ki message velthundi, server mee laptop lo browser open chesthundi. Anthe! ✅"

### 🎬 STEP 0: Requirements (1:00 to 1:30)

"Mundu meeku emi kavalo chusko. Laptop Windows aina Mac aina okay. **Python** install undali, python.org nundi download cheyyandi. Windows vallu, install chesetappudu **'Add Python to PATH'** tick cheyyadam marchipoku, ledante mundu mundu error vasthundi. Free **ngrok** account kavali. Aa tarvata ChatGPT leda Gemini. Antey!

Python undo ledo check cheyyali ante, CMD lo `python --version` kotti chudandi."

### 🎬 STEP 1: Folder + Environment (1:30 to 2:30)

"CMD open cheyyandi. Mundu Downloads folder ki veldam: `cd %USERPROFILE%\Downloads`. Mac vallu Terminal lo `cd ~/Downloads`.

Tarvata folder create cheyyali: `mkdir mcp-browser`, `cd mcp-browser`.

Ippudu environment create cheddam: `python -m venv .venv`. Ikkada oka **important** vishayam: **`.venv`** mundu **dot** undali. Naaku first time ikkade error vachindi, dot marchipoyanu. Meeru alanti mistake cheyyakandi!

Activate cheyyadaniki Windows lo `.venv\Scripts\activate`, Mac lo `source .venv/bin/activate`. Line mundu **(.venv)** vasthe, mee environment ready ✅."

### 🎬 STEP 2: MCP install (2:30 to 3:00)

"Ippudu `pip install "mcp[cli]"`. Quotes tho sahaa kottandi. Install ayyaka, kondaru ki version error vasthundi. Naaku kuda vachindi. Anduke nenu version ni pin chesanu, aa tarvata server run ayyindi. Mee ki error vasthe, description lo command pettanu, adi vaadandi."

### 🎬 STEP 3: Code (3:00 to 4:30)

"Ippudu asalu heart: **code**. `notepad server.py` kotti file create cheyyandi, Mac vallu `nano server.py`. Code motham description lo pettanu, **copy-paste** cheyyandi, thappakunda rayakkaravasaram ledu!

*(Screen: code show)*

Ikkada **rendu tools** unnayi. Okati **open\_url**. Meeru 'open youtube' antey, AI aa URL ni kani pampisthundi, idi browser lo open chesthundi. Rendodi **youtube\_search**, meeru search text istey YouTube results open chesthundi.

Oka chinna vishayam: tool kinda ichina ee chinna description ye AI ki **instructions**. AI adi chadivi 'ee tool ela vaadali' ani artham chesukuntundi. So description clear ga rayandi.

Save cheyyandi: Ctrl+S."

### 🎬 STEP 4: Server run (4:30 to 5:00)

"CMD lo `python server.py` kottandi. Server start ayyindi, **localhost:8000** lo run avthundi. Ee window **close cheyyakandi**, okavela close chesthe server apesthundi, mana connection kuda poyyi."

### 🎬 STEP 5: ngrok setup (5:00 to 6:30)

"Ippudu mana localhost ni internet ki teesukelli ngrok. Windows vallu Microsoft Store open chesi **ngrok** search chesi install cheyyandi. Leda CMD lo `winget install ngrok.ngrok`. Mac vallu `brew install ngrok`.

Tarvata **ngrok.com** lo sign up cheyyandi. Dashboard lo **Authtoken** untundi, adi copy cheyyandi.

Kotha CMD window open cheyyandi. Mukhyam: pata window close cheyyakoodadu, server adi lo run avthundi! Ikkada kottandi: `ngrok config add-authtoken` ani, tarvata mee token paste cheyyandi. Idi **okka sari** chesthe chalu.

Ippudu `ngrok http 8000`. Chudandi, **Forwarding** ane line lo oka **https link** vasthundi. Adi ye mana public URL 🔥. Adi copy cheyyandi."

### 🎬 STEP 6: /mcp add cheyyali (6:30 to 7:00)

"Ee URL ki last lo **/mcp** add cheyyandi. Udaharanaki `https://abcd-1234.ngrok-free.app/mcp`. Idi marchipothe connection fail avthundi, nanu first time ikkade stuck ayyanu 😅. Aa **/mcp** thappakunda undali!"

### 🎬 STEP 7: ChatGPT connect (7:00 to 8:00)

"ChatGPT open chesi **Settings → Connectors** ki vellandi. Custom MCP kosam **Developer mode** on cheyyali. Idi kontha accounts ki beta lo undi, mee account lo option kanipisthe maatrame vasthundi, adi mee plan batti. Add custom connector click chesi, peru istey chalu. URL ikkada paste cheyyandi. Authentication **No auth** pettandi.

Ikkada oka vishayam: ngrok URL public, so evarikaina URL telisthe mee laptop lo websites open cheyyagalaru. So **URL evariki pampakandi**, aipoyaka ngrok stop cheyyandi.

Save cheyyandi, kotha chat open chesi connector enable cheyyandi."

### 🎬 STEP 8: Gemini connect (8:00 to 8:40)

"Gemini lo kuda **Settings → Connectors / Extensions** lo MCP server connect option untundi. Same URL paste cheyyandi. Naa windows pakka pakkane pettanu, so ChatGPT ki Gemini ki okesari connect chesesthunna chudandi!"

### 🎬 STEP 9: Final test (8:40 to 9:30)

"Ippudu test cheddam. Chat lo: **'Open YouTube'**.

*(Laptop lo YouTube open)*

Chudandi! Inka **'Open WhatsApp'**...

*(WhatsApp Web open)*

Inka **'Open YouTube, search for SVSG Tech'**...

*(Channel open)*

Ippudu asalu fun: phone teesukondi. Phone lo ChatGPT open chesi 'Open YouTube' kottandi. Chudandi: **laptop lo** YouTube open ayyindi! Aa feeling... **priceless** 😎.

Ikkada oka vishayam: browser **laptop lo** open avthundi, phone lo kaadu. Laptop on lo undali, CMD windows rendu open lo undali."

### 🎬 DOUBTS (9:30 to 10:30)

**"Laptop off chesthe?"**: "Work cheyyadu. Server laptop lo run avthundi kada."

**"Maru URL marindi!"**: "Free ngrok URL prathi restart ki marathundi. Kotha URL ki /mcp add chesi app lo update cheyyandi."

**"Connect avvatledu!"**: "Check cheyyandi: 1) server run avthunda, 2) ngrok run avthunda, 3) URL ki /mcp undaa, 4) URL lo https undaa."

**"ChatGPT lo option kanipinchatledu!"**: "Idi mee plan batti, developer mode kosam settings check cheyyandi."

**"Idi safe aa?"**: "Ippudu simple version: URL ni private ga pettandi. Inka serious ga vaadali ante API key leda OAuth add cheyyali."

### 🎬 PRODUCTION (10:30 to 11:15)

"Ippudu laptop off ayithe motham apesthundi kada? 24/7 kavali ante **cloud server** lo deploy cheyyali. AWS, DigitalOcean, Railway, Render, edaina okay. Kani oka catch undi: cloud lo browser open ayyedi aa server lo, mee laptop lo kaadu. So cloud kosam **kotha tools** rayali, files read cheyyadam, search cheyyadam, API call cheyyadam laanti. Laptop control kavali ante **ngrok** leda **Cloudflare Tunnel**, adi free, fixed URL istundi. Production lo **authentication** thappanisari."

### 🎬 OUTRO (11:15 to 11:45)

"So idi starting matrame. Next video lo **mee laptop folders ni ChatGPT chadivelaa** chestham, file read, search, inka screenshot kuda. Ee video nachindi ante **like**, mee friends ki **share**, **SVSG Tech** ni **subscribe** cheyyandi. Doubts unte comment lo adagandi. See you in the next one! 🚀"

## 7. Quick tips

- Hook ki phone screen recording + laptop footage **split screen** lo chupinchu
- URL / authtoken blur cheyyadam marchipoku
- Code ni screen lo 5 sec pause chesi chupinchu, description lo link pettu
- Chapters (timestamps) add cheyyi
- Next: thumbnail prompt design
