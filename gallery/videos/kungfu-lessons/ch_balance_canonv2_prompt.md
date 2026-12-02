# ch_balance_canonv2 — פרומפט + QC

- **תאריך:** 2026-12-02
- **מנוע:** LTX-Video distilled (Lightricks/ltx-video-distilled) דרך gradio_client על ZeroGPU, api /image_to_video
- **חשבון:** sun-shimi (HF_TOKEN מתוך /tmp/hf_token)
- **מידות:** 768x768 · **משך מבוקש:** 5s · **duration_ui=5** · ui_frames_to_use=9 · ui_guidance_scale=1 · improve_texture_flag=True
- **seed שנעשה בו שימוש:** 48858924
- **פריים פתיחה:** https://base44.app/api/apps/6a7a26d976bbf507dee190b7/files/mp/public/6a7a26d976bbf507dee190b7/b9cdeebe3_20261023_canon_standing_front.jpg
- **הערת ג'וב:** RE-RENDER V2: canon V30 anchor (old anchor had pre-lock outfit), same motion prompt

## פרומפט התנועה
Wide full shot, static camera, her entire body from head to toe stays fully in frame throughout, no camera movement, no zoom. She rises from her stance onto one leg into a slow controlled single-leg balance hold, arms extending outward for stability, her body sways with realistic micro-corrections as she fights for balance, then she sets the foot down softly and gives a small confident nod. Realistic balance and weight shift, static camera, constant studio light.  Throughout the motion her thin airy chantilly lace top moves freely and independently, flowing and swaying naturally with her movement and gravity, fully detached from her body. 

## Negative prompt
worst quality, inconsistent motion, blurry, jittery, distorted

## QC (03_production.md)
PASS 768x768 h264 5.10s YDIF med 1.827 static 0.7% dark-corner +7.9%

## סטטוס
ממתין לאישור הבעלים לפני הטמעה בשיעור. לא הוטמע אוטומטית.
