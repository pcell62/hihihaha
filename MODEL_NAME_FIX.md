# 🔧 Model Name Fix

## Current Issue

Getting `404 NOT_FOUND` errors because model naming has changed in the new `google-genai` package.

## What I've Done

✅ **Updated to:** `gemini-1.5-flash-latest`

This is the correct naming format for the new API package.

## How to Find Available Models

I've created a helper script for you. Run this to see all models available for your API key:

```bash
python list_models.py
```

This will show you:
- All available model names
- Which ones work with your API key
- Recommended models for free tier

## Model Names That Should Work

Try these in order (already set to first one):

1. ✅ **`gemini-1.5-flash-latest`** (Currently set - recommended!)
2. **`gemini-1.5-pro-latest`** (More powerful, slower)
3. **`gemini-1.5-flash`** (Without -latest suffix)
4. **`gemini-1.5-pro`** (Without -latest suffix)

## How to Change Model

Edit `llm_service.py`, line 13:

```python
self.model_name = "gemini-1.5-flash-latest"  # Change this line
```

## Testing the Fix

### Option 1: Run the Model Checker
```bash
python list_models.py
```

### Option 2: Test in Your App
1. Restart your Streamlit app (if running)
2. Go to Inbox tab
3. Click "Process" on one email
4. Should work now! ✅

## Why the Confusion?

The new `google-genai` package uses different naming from the old `google-generativeai` package:

| Old Package | New Package |
|-------------|-------------|
| `gemini-pro` | `gemini-1.5-flash-latest` |
| `gemini-1.5-flash` | `gemini-1.5-flash-latest` |
| `gemini-1.5-pro` | `gemini-1.5-pro-latest` |

The `-latest` suffix points to the most recent stable version of that model family.

## Current Configuration

**File:** `llm_service.py`
```python
self.model_name = "gemini-1.5-flash-latest"
```

**Package:** `google-genai` (not `google-generativeai`)

**Free Tier:** ✅ Yes, this model has good free tier limits

## If Still Not Working

Run the model checker and try the models it shows:

```bash
python list_models.py
```

Then update line 13 in `llm_service.py` with a model name from the list.

---

**Updated:** November 30, 2025  
**Model:** gemini-1.5-flash-latest  
**Package:** google-genai  
**Status:** 🔄 Testing needed

