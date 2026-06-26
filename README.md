# dictee-manifests

Public host for Dictee's model manifest (`manifests/models.json`). The Dictee app
fetches this to discover model files (hosted on Hugging Face) + their sha256/sizes.
Source of truth lives in the private `dictee` repo under `manifests/`; this mirror
exists because the app needs an **unauthenticated public** fetch. No secrets here —
just public Hugging Face URLs + content hashes.
