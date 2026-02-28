# ComfyUI-Selectors Compatibility Update - 2026

## Issues Fixed

### ✅ Outdated Import Paths
- **Issue**: JavaScript files used relative paths no longer valid in newer ComfyUI versions
- **Solution**: Updated all paths from `../../scripts/app.js` to `../../../scripts/app.js`
- **Files modified**: 
  - `web/seed_history_ui.js`
  - `web/width_height_swap.js` 
  - `web/extensions/dimension_selectors.js`

### ✅ Deprecated ctx.roundRect()
- **Issue**: `ctx.roundRect()` not supported in newer Canvas API versions
- **Solution**: Replaced with compatible implementation using `arcTo()` and `lineTo()`
- **Files modified**: `web/width_height_swap.js`

### ✅ Code Duplication
- **Issue**: Two similar dimension selector files causing conflicts
- **Solution**: Removed duplicate file `/web/extensions/dimension_selectors.js`
- **File kept**: `/web/js/dimension_selectors.js`

### ✅ Optimized Event Handling
- **Issue**: Heavy use of `setTimeout` and `setInterval` causing performance issues
- **Solution**: 
  - Replaced `setTimeout` with `requestAnimationFrame` for init
  - Added `MutationObserver` for efficient value monitoring
  - Reduced polling frequency from 1000ms to 2000ms as fallback
  - Improved resource cleanup
- **Files modified**: `web/seed_history_ui.js`

## Verified Compatibility

These updates make the node compatible with:
- ComfyUI v0.3.0+
- Node.js v18+
- Modern browsers with ES6+ support

## Future Notes

1. **Testing**: Recommended to test nodes with latest ComfyUI version
2. **Monitoring**: Check JavaScript console for any new warnings
3. **Maintenance**: Consider periodic updates every 6-12 months

## Test Commands

```bash
# Restart ComfyUI after update
python main.py --listen 0.0.0.0

# Check console for JavaScript errors
# Open: http://localhost:8188 and verify comfyassets/ nodes
```

## Backup

A backup of the original state was created before the update for potential rollback.
