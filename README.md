# CachedAsyncImage

Load a remote image in SwiftUI and reuse it across views and app launches. The shared cache checks memory first, then disk, then the network. Requests for the same URL share one download.

## Show a thumbnail

```swift
import SwiftUI
import CachedAsyncImage

struct Thumbnail: View {
    let url: URL

    var body: some View {
        CachedAsyncImage(url: url) { phase in
            switch phase {
            case .empty:
                ProgressView()
            case .success(let image):
                image.resizable().scaledToFit()
            case .failure:
                Image(systemName: "photo")
            }
        }
        .frame(width: 72, height: 72)
    }
}
```

For the built-in progress indicator and error image, use `CachedAsyncImage(url: url)`.

## Install with Swift Package Manager

In Xcode, choose **File → Add Package Dependencies** and enter
`https://github.com/iamducnhat/CachedAsyncImage.git`.

Or add the package to the dependencies in `Package.swift`.

```swift
.package(url: "https://github.com/iamducnhat/CachedAsyncImage.git", from: "1.0.2")
```

Add `"CachedAsyncImage"` to your target’s dependencies. The package has no third-party dependencies.

## Prefetch and remove images

```swift
import Foundation
import CachedAsyncImage

func prefetchThumbnails(_ urls: [URL]) async {
    await ImageCache.shared.prefetch(urls: urls)
}

func invalidateThumbnail(at url: URL) async {
    await ImageCache.shared.removeImage(for: url)
}
```

The cache key is the full URL. If the image changes at the same URL, remove the old entry before loading the replacement.

| Operation | Effect |
| --- | --- |
| `try await ImageCache.shared.image(for: url)` | Loads the platform image directly. |
| `await ImageCache.shared.cleanupExpired()` | Removes expired disk entries and returns the count. |
| `await ImageCache.shared.diskCacheSize()` | Reports the size of the disk cache in bytes. |
| `try await ImageCache.shared.clearAll()` | Clears memory and disk entries. |

The [default disk policy](Sources/CachedAsyncImage/CachePolicy.swift) expires entries after 30 days. [DiskCache](Sources/CachedAsyncImage/DiskCache.swift) checks the age when it reads a file. In-memory images can remain available until eviction or explicit removal. The operating system can reclaim the cache directory earlier.

## Compatibility

The [package manifest](Package.swift) targets Swift 6, iOS 15, macOS 12, tvOS 15 and watchOS 8 or later. Building for macOS 12 or 13 with Swift 6.4 produces availability warnings for the `Sendable` conformance of `NSImage`, which starts in macOS 14.

## License

[MIT](LICENSE) © 2026 Nguyen Duc Nhat
