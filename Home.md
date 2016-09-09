### 车窗雾气效果

```
    public void onDrawPencelMode(Canvas canvas) {
        canvas.save();
        canvas.drawBitmap(mBitmap, mSrc, mDst, mPaint);
        if (mDelegate != null && mDelegate.mPaths.size() > 0) {
            for (Path path : mDelegate.mPaths) {
                canvas.drawPath(path, mPaint);
            }
        }
        canvas.restore();
    }

    public void onDrawBlurMode(Canvas canvas) {
        int saveFlags = Canvas.MATRIX_SAVE_FLAG | Canvas.CLIP_SAVE_FLAG | Canvas.HAS_ALPHA_LAYER_SAVE_FLAG | Canvas.FULL_COLOR_LAYER_SAVE_FLAG | Canvas.CLIP_TO_LAYER_SAVE_FLAG;
        canvas.drawBitmap(mBitmap, mSrc, mDst, mPaint);
        canvas.saveLayer(0, 0, getWidth(), getHeight(), null, saveFlags);
        if (mDelegate != null && mDelegate.mPaths.size() > 0) {
            for (Path path : mDelegate.mPaths) {
                canvas.drawPath(path, mPaint);
            }
        }
        mPaint.setXfermode(mShaderXFermode);
        canvas.drawBitmap(mBitmap, mSrc, mDst, mPaint);
        mPaint.setXfermode(null);
        canvas.restore();
    }
```