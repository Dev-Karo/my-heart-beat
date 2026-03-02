# 🎵 How to Add Your Own Music

## ⚠️ IMPORTANT: Music URLs Need to Be Added

The website is ready, but you need to add your own music URLs for songs 2-7 to work.

Currently:
- ✅ Song 1 (I Wanna Grow Old With You) - Has working URL
- ❌ Songs 2-7 - Need your own URLs

## 🎯 Quick Solution - 3 Options:

### **Option 1: Use Your Own MP3 Files (Recommended)**

1. **Get your MP3 files** of the songs you want
2. **Upload to a hosting service:**
   - **Google Drive** (easiest):
     - Upload the MP3
     - Right-click → Share → Get link
     - Change to "Anyone with the link"
     - Copy the link
     - Convert it: Change `https://drive.google.com/file/d/FILE_ID/view` to `https://drive.google.com/uc?export=download&id=FILE_ID`
   
   - **Dropbox**:
     - Upload the MP3
     - Get share link
     - Change `dl=0` to `dl=1` at the end of the URL
   
   - **File hosting** (e.g., Catbox.moe, Vocaroo):
     - Upload and get direct MP3 link

3. **Add URLs to the code:**
   - Open `index.html` in a text editor (Notepad, VS Code, etc.)
   - Find line ~1088 (search for "MUSIC PLAYLIST")
   - Replace `'YOUR_MP3_URL_HERE.mp3'` with your actual URLs

---

### **Option 2: Use Royalty-Free Music**

If you don't have the actual songs, use romantic royalty-free music:

**Free Music Sources:**
1. **Pixabay Music** - https://pixabay.com/music/
   - Search for "romantic" or "love"
   - Download MP3
   - Upload to Google Drive (see Option 1)

2. **Bensound** - https://www.bensound.com/
   - Free romantic tracks
   - Direct download links available

3. **YouTube Audio Library**
   - Search "romantic instrumental"
   - Download and upload to your hosting

---

### **Option 3: Keep Just One Song**

If you want to keep it simple:

1. Open `index.html`
2. Find the playlist section (line ~1075)
3. Delete all songs except the first one
4. The site will just play "I Wanna Grow Old With You" on repeat

**Delete this:**
```javascript
  },
  {
    title: 'When You Kiss Me',
    // ... delete entire song object
  },
  // Delete all other songs too
```

**Keep only:**
```javascript
const playlist = [
  {
    title: 'I Wanna Grow Old With You',
    artist: 'Westlife',
    sources: [
      'https://archive.org/download/IDon39tWannaFight/...',
    ]
  }
];
```

---

## 📝 Step-by-Step: Adding Music to Google Drive

This is the EASIEST method:

### Step 1: Upload to Google Drive
1. Go to https://drive.google.com
2. Click "New" → "File upload"
3. Select your MP3 file
4. Wait for upload to complete

### Step 2: Get the Link
1. Right-click on the uploaded file
2. Click "Share"
3. Change to "Anyone with the link can view"
4. Click "Copy link"

### Step 3: Convert the Link
**Original link looks like:**
```
https://drive.google.com/file/d/1ABC123XYZ456/view?usp=sharing
```

**Convert to:**
```
https://drive.google.com/uc?export=download&id=1ABC123XYZ456
```

(Copy the ID part between `/d/` and `/view`)

### Step 4: Add to Code
1. Open `index.html` in Notepad or any text editor
2. Find this part (around line 1095):
```javascript
{
  title: 'When You Kiss Me',
  artist: 'Shania Twain',
  sources: [
    'YOUR_MP3_URL_HERE.mp3',  // ← Replace this line
  ]
},
```

3. Replace `'YOUR_MP3_URL_HERE.mp3'` with your converted link:
```javascript
{
  title: 'When You Kiss Me',
  artist: 'Shania Twain',
  sources: [
    'https://drive.google.com/uc?export=download&id=1ABC123XYZ456',
  ]
},
```

4. Repeat for all songs
5. Save the file
6. Open it in your browser to test!

---

## 🎯 Example - Complete Working Playlist:

```javascript
const playlist = [
  {
    title: 'I Wanna Grow Old With You',
    artist: 'Westlife',
    sources: [
      'https://archive.org/download/IDon39tWannaFight/I%20Wanna%20Grow%20Old%20With%20You%20-%20Westlife.mp3',
    ]
  },
  {
    title: 'When You Kiss Me',
    artist: 'Shania Twain',
    sources: [
      'https://drive.google.com/uc?export=download&id=YOUR_FILE_ID_1',
    ]
  },
  {
    title: "You're Still The One",
    artist: 'Shania Twain',
    sources: [
      'https://drive.google.com/uc?export=download&id=YOUR_FILE_ID_2',
    ]
  },
  // ... etc
];
```

---

## ✅ Testing:

1. Save your changes to `index.html`
2. Open the file in Chrome or Firefox
3. Tap the envelope to open
4. Click the ► next button
5. Song should change and start playing!

---

## 🆘 Troubleshooting:

**"Next button doesn't work":**
- Check that your URLs end with `.mp3`
- Make sure Google Drive links are converted properly
- Test the URL by pasting it directly in browser - it should download

**"Song shows but doesn't play":**
- URL might not be a direct MP3 link
- Try converting the Google Drive link again
- Make sure the file is actually an MP3

**"Still stuck":**
- Use Option 3 (keep just one song)
- Or use royalty-free music from Bensound/Pixabay

---

**Need help?** The first song works as a template - just copy that pattern for the others!
