# Physician’s Guide

## How to Use DermAI
1. Log in as a **physician** (account must be created and activated by an admin).
2. Upload a **clinical image** of a skin lesion (JPG or PNG).
3. Receive an **AI-assisted diagnostic report** containing:
   - Class probabilities for the selected diagnostic scenario
   - **Grad-CAM heatmap** highlighting regions influencing the prediction
   - Interpretive recommendation (e.g., “Suggestive of virchowian leprosy – refer for clinical confirmation”)

## Interpreting the Report
- The system **does not replace clinical judgment**.
- Use Grad-CAM to understand *why* the model made a decision.
- If the result contradicts clinical findings or shows low confidence, **disregard the output** and follow standard protocols.

**Remember**: DermAI is a **research tool**, not a regulated diagnostic device.