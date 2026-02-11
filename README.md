# Mobile Recorder Test App

A minimal test app to check screen recording, camera, and microphone capabilities on mobile browsers.

## ⚠️ Important Limitations

### What Works:
- ✅ **Camera Recording**: Works on most mobile browsers (iOS Safari, Android Chrome)
- ✅ **Microphone Recording**: Works on all mobile browsers
- ⚠️ **Screen Recording**: Only works on **Android Chrome** (not iOS Safari)

### What DOESN'T Work:
- ❌ **System Audio Capture**: Impossible on ALL mobile browsers due to security restrictions
- ❌ **iOS Screen Recording**: Not supported by Safari/iOS browsers
- ❌ **Background Recording**: Most browsers stop recording when app is backgrounded

## Deployment Instructions

### 1. Push to GitHub

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Mobile recorder test app"

# Add your GitHub repository as remote
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git push -u origin main
```

### 2. Deploy to Vercel

**Option A: Via Vercel Website (Easiest)**
1. Go to [vercel.com](https://vercel.com)
2. Sign in with GitHub
3. Click "Add New Project"
4. Import your GitHub repository
5. Click "Deploy" (no configuration needed)

**Option B: Via Vercel CLI**
```bash
# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# Deploy
vercel

# Follow the prompts (accept defaults)
```

### 3. Test on Mobile

1. Open the Vercel deployment URL on your smartphone browser
2. Test each recording type:
   - **Camera**: Should work on most phones
   - **Microphone**: Should work on all phones
   - **Screen**: Only works on Android Chrome

## Expected Results

### Android Chrome:
- Screen Recording: ✅ Works (but NO system audio)
- Camera: ✅ Works
- Microphone: ✅ Works

### iOS Safari:
- Screen Recording: ❌ Not supported
- Camera: ✅ Works
- Microphone: ✅ Works

## Technical Details

- Pure HTML/CSS/JavaScript (no build step)
- Uses MediaRecorder API
- Uses getUserMedia API for camera/mic
- Uses getDisplayMedia API for screen (where supported)
- All recordings download as WebM files

## Why System Audio Doesn't Work

Mobile browsers block system audio capture for security and privacy reasons:
- Prevents malicious websites from recording calls, videos, music
- Browser vendors (Apple, Google) explicitly disable this feature
- No workaround exists in web browsers

## Alternative Solutions for Full Screen Recording with Audio

If you need screen recording WITH system audio, you need:
1. **Native Mobile App** (not web browser)
   - iOS: Use ReplayKit framework
   - Android: Use MediaProjection API
2. **Desktop Browser** (Chrome/Edge on Windows/Mac)
   - Screen recording with system audio works on desktop

## Files

- `index.html` - Main app (single file, no dependencies)
- `vercel.json` - Vercel configuration
- `package.json` - Project metadata
- `README.md` - This file

## License

MIT
