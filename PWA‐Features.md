# PWA Features

Progressive Web App implementation for Expo Tournament platform.

## 📱 PWA Overview

The tournament platform is built as a Progressive Web App (PWA), providing a native app-like experience across all devices while maintaining web accessibility.

## 🎯 PWA Benefits

### User Experience
- **App-like Interface**: Native mobile app feel
- **Offline Functionality**: Core features work without internet
- **Fast Loading**: Cached resources for instant startup
- **Push Notifications**: Real-time tournament updates
- **Cross-Platform**: Works on iOS, Android, and desktop

### Technical Advantages
- **Single Codebase**: One app for all platforms
- **No App Store**: Direct installation from browser
- **Automatic Updates**: Seamless version updates
- **Lower Development Cost**: Web technologies only
- **SEO Benefits**: Search engine indexable

## 📋 Web App Manifest

### Manifest Configuration (`manifest.json`)

```json
{
  "name": "Expo Tournament",
  "short_name": "Expo Tournament",
  "description": "Premium tournament gaming platform with real cash prizes",
  "start_url": "/index.php",
  "display": "standalone",
  "background_color": "#1a202c",
  "theme_color": "#3182ce",
  "orientation": "portrait-primary",
  "categories": ["games", "entertainment", "sports"],
  "lang": "en",
  "dir": "ltr",
  "scope": "/",
  "icons": [
    {
      "src": "uploads/logo.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "maskable any"
    },
    {
      "src": "uploads/logo.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable any"
    }
  ],
  "screenshots": [
    {
      "src": "uploads/screenshot-mobile.png",
      "sizes": "360x640",
      "type": "image/png",
      "form_factor": "narrow"
    },
    {
      "src": "uploads/screenshot-desktop.png",
      "sizes": "1280x720",
      "type": "image/png",
      "form_factor": "wide"
    }
  ]
}
```

### Manifest Features

**App Identity:**
- `name`: Full application name for installation
- `short_name`: Abbreviated name for home screen
- `description`: App store description
- `icons`: Multiple sizes for different contexts

**Display Configuration:**
- `display: "standalone"`: Hides browser UI
- `orientation`: Locks to portrait mode
- `theme_color`: Browser theme customization
- `background_color`: Splash screen background

**App Metadata:**
- `categories`: App store categorization
- `screenshots`: Installation preview images
- `scope`: URL scope for PWA functionality

## ⚙️ Service Worker Implementation

### Service Worker Registration

**Main Registration (`index.php`):**
```javascript
if ('serviceWorker' in navigator) {
    window.addEventListener('load', function() {
        navigator.serviceWorker.register('/sw.js')
            .then(function(registration) {
                console.log('SW registered: ', registration);
                
                // Check for updates
                registration.addEventListener('updatefound', function() {
                    const newWorker = registration.installing;
                    newWorker.addEventListener('statechange', function() {
                        if (newWorker.state === 'installed' && navigator.serviceWorker.controller) {
                            // New version available
                            showUpdateNotification();
                        }
                    });
                });
            })
            .catch(function(registrationError) {
                console.log('SW registration failed: ', registrationError);
            });
    });
}
```

### Service Worker Core (`sw.js`)

**Cache Strategy:**
```javascript
const CACHE_NAME = 'expo-tournament-v1.0.0';
const OFFLINE_URL = '/offline.html';

// Resources to cache immediately
const PRECACHE_RESOURCES = [
    '/',
    '/index.php',
    '/login.php',
    '/offline.html',
    '/uploads/logo.png',
    'https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css',
    'https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css'
];

// Install event - cache resources
self.addEventListener('install', function(event) {
    event.waitUntil(
        caches.open(CACHE_NAME)
            .then(function(cache) {
                return cache.addAll(PRECACHE_RESOURCES);
            })
            .then(function() {
                return self.skipWaiting();
            })
    );
});

// Activate event - clean old caches
self.addEventListener('activate', function(event) {
    event.waitUntil(
        caches.keys().then(function(cacheNames) {
            return Promise.all(
                cacheNames.map(function(cacheName) {
                    if (cacheName !== CACHE_NAME) {
                        return caches.delete(cacheName);
                    }
                })
            );
        }).then(function() {
            return self.clients.claim();
        })
    );
});
```

**Fetch Strategy:**
```javascript
// Fetch event - network first, then cache
self.addEventListener('fetch', function(event) {
    // Skip non-GET requests
    if (event.request.method !== 'GET') {
        return;
    }

    // Skip external requests
    if (!event.request.url.startsWith(self.location.origin)) {
        return;
    }

    event.respondWith(
        // Try network first
        fetch(event.request)
            .then(function(response) {
                // If successful, update cache
                if (response.status === 200) {
                    const responseClone = response.clone();
                    caches.open(CACHE_NAME)
                        .then(function(cache) {
                            cache.put(event.request, responseClone);
                        });
                }
                return response;
            })
            .catch(function() {
                // Network failed, try cache
                return caches.match(event.request)
                    .then(function(response) {
                        if (response) {
                            return response;
                        }
                        
                        // Show offline page for navigation requests
                        if (event.request.mode === 'navigate') {
                            return caches.match(OFFLINE_URL);
                        }
                    });
            })
    );
});
```

## 🔄 Caching Strategies

### Cache-First Strategy (Static Resources)

**Implementation:**
```javascript
// For static assets (CSS, JS, images)
function cacheFirst(request) {
    return caches.match(request)
        .then(function(response) {
            // Return cached version if available
            if (response) {
                return response;
            }
            
            // Fetch from network and cache
            return fetch(request)
                .then(function(response) {
                    if (response.status === 200) {
                        const responseClone = response.clone();
                        caches.open(CACHE_NAME)
                            .then(function(cache) {
                                cache.put(request, responseClone);
                            });
                    }
                    return response;
                });
        });
}
```

### Network-First Strategy (Dynamic Content)

**Implementation:**
```javascript
// For API calls and dynamic pages
function networkFirst(request) {
    return fetch(request)
        .then(function(response) {
            // Update cache with fresh data
            if (response.status === 200) {
                const responseClone = response.clone();
                caches.open(CACHE_NAME)
                    .then(function(cache) {
                        cache.put(request, responseClone);
                    });
            }
            return response;
        })
        .catch(function() {
            // Fallback to cache if network fails
            return caches.match(request);
        });
}
```

### Stale-While-Revalidate (Frequent Updates)

**Implementation:**
```javascript
// For tournament data that changes frequently
function staleWhileRevalidate(request) {
    return caches.match(request)
        .then(function(response) {
            // Always try to fetch fresh data in background
            const fetchPromise = fetch(request)
                .then(function(response) {
                    if (response.status === 200) {
                        const responseClone = response.clone();
                        caches.open(CACHE_NAME)
                            .then(function(cache) {
                                cache.put(request, responseClone);
                            });
                    }
                    return response;
                });
            
            // Return cached version immediately if available
            return response || fetchPromise;
        });
}
```

## 📵 Offline Functionality

### Offline Page Implementation

**Offline Page (`offline.html`):**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Offline - Expo Tournament</title>
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
</head>
<body class="bg-gray-900 text-white min-h-screen flex items-center justify-center">
    <div class="text-center p-8">
        <i class="fas fa-wifi-slash text-6xl text-red-500 mb-6"></i>
        <h1 class="text-3xl font-bold mb-4">You're Offline</h1>
        <p class="text-gray-300 mb-6 max-w-md">
            It looks like you've lost your internet connection. 
            Please check your connection and try again.
        </p>
        <button onclick="window.location.reload()" 
                class="bg-blue-600 hover:bg-blue-700 px-6 py-3 rounded-lg font-semibold">
            Try Again
        </button>
        
        <div class="mt-8 p-4 bg-gray-800 rounded-lg max-w-md mx-auto">
            <h3 class="font-semibold mb-2">Available Offline:</h3>
            <ul class="text-sm text-gray-300 space-y-1">
                <li>• View cached tournament list</li>
                <li>• Check your profile</li>
                <li>• Browse previous matches</li>
                <li>• Read rules and policies</li>
            </ul>
        </div>
    </div>
</body>
</html>
```

### Offline Data Storage

**Local Storage for User Data:**
```javascript
// Cache user session data
function cacheUserData(userData) {
    localStorage.setItem('expo_user_cache', JSON.stringify({
        user: userData,
        timestamp: Date.now(),
        tournaments: getUserTournaments(),
        wallet_balance: userData.wallet_balance
    }));
}

// Retrieve cached user data when offline
function getCachedUserData() {
    const cached = localStorage.getItem('expo_user_cache');
    if (cached) {
        const data = JSON.parse(cached);
        // Check if cache is less than 1 hour old
        if (Date.now() - data.timestamp < 3600000) {
            return data;
        }
    }
    return null;
}
```

**IndexedDB for Tournament Data:**
```javascript
// Store tournament data in IndexedDB
function storeTournamentData(tournaments) {
    const request = indexedDB.open('ExpoTournamentDB', 1);
    
    request.onsuccess = function(event) {
        const db = event.target.result;
        const transaction = db.transaction(['tournaments'], 'readwrite');
        const store = transaction.objectStore('tournaments');
        
        tournaments.forEach(function(tournament) {
            store.put(tournament);
        });
    };
}
```

## 🔔 Push Notifications

### Notification Setup

**Service Worker Notification Handler:**
```javascript
// Push notification event
self.addEventListener('push', function(event) {
    const options = {
        body: 'New tournament starting soon!',
        icon: '/uploads/logo.png',
        badge: '/uploads/logo.png',
        vibrate: [100, 50, 100],
        data: {
            dateOfArrival: Date.now(),
            primaryKey: '2'
        },
        actions: [
            {
                action: 'explore',
                title: 'View Tournament',
                icon: '/uploads/icons/explore.png'
            },
            {
                action: 'close',
                title: 'Close',
                icon: '/uploads/icons/close.png'
            }
        ]
    };

    event.waitUntil(
        self.registration.showNotification('Expo Tournament', options)
    );
});

// Notification click handler
self.addEventListener('notificationclick', function(event) {
    event.notification.close();

    if (event.action === 'explore') {
        // Open tournament page
        event.waitUntil(
            clients.openWindow('/my_tournaments.php')
        );
    } else if (event.action === 'close') {
        // Just close notification
        return;
    } else {
        // Default action - open app
        event.waitUntil(
            clients.openWindow('/')
        );
    }
});
```

### Notification Permission

**Request Permission:**
```javascript
// Request notification permission on app load
function requestNotificationPermission() {
    if ('Notification' in window && 'serviceWorker' in navigator) {
        Notification.requestPermission().then(function(permission) {
            if (permission === 'granted') {
                subscribeToNotifications();
            }
        });
    }
}

// Subscribe to push notifications
function subscribeToNotifications() {
    navigator.serviceWorker.ready.then(function(registration) {
        return registration.pushManager.subscribe({
            userVisibleOnly: true,
            applicationServerKey: 'YOUR_VAPID_PUBLIC_KEY'
        });
    }).then(function(subscription) {
        // Send subscription to server
        sendSubscriptionToServer(subscription);
    });
}
```

## 📲 Installation Features

### Installation Prompt

**Add to Home Screen Prompt:**
```javascript
let deferredPrompt;

window.addEventListener('beforeinstallprompt', function(e) {
    // Prevent default mini-infobar
    e.preventDefault();
    
    // Store event for later use
    deferredPrompt = e;
    
    // Show custom install button
    showInstallButton();
});

function showInstallButton() {
    const installButton = document.getElementById('install-button');
    if (installButton) {
        installButton.style.display = 'block';
        installButton.addEventListener('click', function() {
            installApp();
        });
    }
}

function installApp() {
    if (deferredPrompt) {
        deferredPrompt.prompt();
        deferredPrompt.userChoice.then(function(choiceResult) {
            if (choiceResult.outcome === 'accepted') {
                console.log('User accepted installation');
                // Track installation analytics
                trackEvent('pwa_install', 'accepted');
            } else {
                console.log('User dismissed installation');
                trackEvent('pwa_install', 'dismissed');
            }
            deferredPrompt = null;
        });
    }
}
```

### Installation Detection

**Detect When App is Installed:**
```javascript
window.addEventListener('appinstalled', function(e) {
    console.log('PWA was installed');
    
    // Hide install button
    const installButton = document.getElementById('install-button');
    if (installButton) {
        installButton.style.display = 'none';
    }
    
    // Track installation
    trackEvent('pwa_install', 'completed');
    
    // Show welcome message
    showWelcomeMessage();
});

// Check if app is running in standalone mode
function isStandalone() {
    return window.matchMedia('(display-mode: standalone)').matches ||
           window.navigator.standalone === true;
}

// Show different UI for installed app
if (isStandalone()) {
    document.body.classList.add('standalone-mode');
}
```

## 🔄 Update Management

### App Update Detection

**Update Notification:**
```javascript
let refreshing;

navigator.serviceWorker.addEventListener('controllerchange', function() {
    if (refreshing) return;
    window.location.reload();
    refreshing = true;
});

// Check for service worker updates
function checkForUpdates() {
    if ('serviceWorker' in navigator) {
        navigator.serviceWorker.getRegistration().then(function(registration) {
            if (registration) {
                registration.update();
            }
        });
    }
}

// Show update available notification
function showUpdateNotification() {
    const notification = document.createElement('div');
    notification.className = 'update-notification';
    notification.innerHTML = `
        <div class="bg-blue-600 text-white p-4 fixed top-0 left-0 right-0 z-50">
            <div class="container mx-auto flex items-center justify-between">
                <span>New version available!</span>
                <button onclick="location.reload()" class="bg-white text-blue-600 px-4 py-2 rounded">
                    Update Now
                </button>
            </div>
        </div>
    `;
    document.body.appendChild(notification);
}

// Check for updates every 30 minutes
setInterval(checkForUpdates, 30 * 60 * 1000);
```

## 📊 PWA Analytics

### Performance Monitoring

**Track PWA Metrics:**
```javascript
// Track installation funnel
function trackInstallationFunnel(step) {
    const metrics = {
        'prompt_shown': 'Installation prompt displayed',
        'prompt_accepted': 'User accepted installation',
        'prompt_dismissed': 'User dismissed installation',
        'install_completed': 'App successfully installed'
    };
    
    if (typeof gtag !== 'undefined') {
        gtag('event', step, {
            event_category: 'PWA Installation',
            event_label: metrics[step]
        });
    }
}

// Monitor offline usage
function trackOfflineUsage() {
    if (!navigator.onLine) {
        const offlineStart = Date.now();
        
        window.addEventListener('online', function() {
            const offlineDuration = Date.now() - offlineStart;
            
            if (typeof gtag !== 'undefined') {
                gtag('event', 'offline_usage', {
                    event_category: 'PWA Performance',
                    event_label: 'Offline Duration',
                    value: Math.round(offlineDuration / 1000) // seconds
                });
            }
        });
    }
}

// Track cache performance
function trackCachePerformance(request, cacheHit) {
    if (typeof gtag !== 'undefined') {
        gtag('event', 'cache_performance', {
            event_category: 'PWA Performance',
            event_label: cacheHit ? 'Cache Hit' : 'Cache Miss',
            custom_map: {
                custom_dimension_1: request.url
            }
        });
    }
}
```

## 🎨 PWA-Specific Styling

### Standalone Mode Styles

**CSS for Installed App:**
```css
/* Styles for standalone mode */
@media (display-mode: standalone) {
    .standalone-mode {
        /* Remove any browser-specific margins */
        margin: 0;
        padding: 0;
    }
    
    /* Add status bar padding for iOS */
    .header {
        padding-top: env(safe-area-inset-top);
    }
    
    /* Adjust for home indicator on iOS */
    .footer {
        padding-bottom: env(safe-area-inset-bottom);
    }
    
    /* Hide browser-specific elements */
    .browser-only {
        display: none;
    }
    
    /* Show PWA-specific elements */
    .pwa-only {
        display: block;
    }
}

/* Safe area support for notched devices */
.safe-area-container {
    padding-left: env(safe-area-inset-left);
    padding-right: env(safe-area-inset-right);
}
```

### Responsive PWA Design

**Mobile-First Approach:**
```css
/* Mobile-first PWA styles */
.container {
    width: 100%;
    max-width: 100vw;
    margin: 0 auto;
    padding: 0 1rem;
}

/* Tablet landscape and desktop */
@media (min-width: 768px) {
    .container {
        max-width: 768px;
        padding: 0 2rem;
    }
}

/* Large desktop */
@media (min-width: 1024px) {
    .container {
        max-width: 1024px;
    }
}

/* Touch-friendly interactive elements */
.touch-target {
    min-height: 44px;
    min-width: 44px;
    display: flex;
    align-items: center;
    justify-content: center;
}
```

---

**This PWA implementation provides a comprehensive native app experience while maintaining web accessibility and ease of deployment.**
