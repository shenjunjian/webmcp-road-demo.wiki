Welcome to the webmcp-road-demo wiki!
function insertFurion() {
  if (typeof document === 'undefined') return
  window.__fr = window.__fr || {}
  window.__fr.config = {
    appId: 'C49090620DD44DFD8E3CA5911408CBBE',
    setting: 'api,jsTrack,uba,longtask,rtti,fps',
    hashMode: true,
    smartJsErr: false
  }
  const script = document.createElement('script')
  script.src = browser.runtime.getURL('vendor/furion-cdn.min.js')
  script.async = true
  document.head.appendChild(script)
}