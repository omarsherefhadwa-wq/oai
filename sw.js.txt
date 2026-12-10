/* OAI service worker - shows push notifications and opens the app on tap.
   Keep this file next to index.html (the site root of the app).
   Made by OHADWA */

self.addEventListener("install", function () {
  self.skipWaiting();
});

self.addEventListener("activate", function (event) {
  event.waitUntil(self.clients.claim());
});

self.addEventListener("push", function (event) {
  var data = {};
  try {
    data = event.data ? event.data.json() : {};
  } catch (e) {
    try {
      data = { body: event.data ? event.data.text() : "" };
    } catch (e2) {
      data = {};
    }
  }
  if (!data || typeof data !== "object") data = {};

  var title = data.title || "OAI";
  var body = data.body || "";
  var tag = data.tag || "oai";

  var options = {
    body: body,
    tag: tag,
    dir: "rtl",
    lang: "ar",
    renotify: true
  };

  event.waitUntil(self.registration.showNotification(title, options));
});

self.addEventListener("notificationclick", function (event) {
  event.notification.close();
  event.waitUntil(
    self.clients.matchAll({ type: "window", includeUncontrolled: true }).then(function (list) {
      for (var i = 0; i < list.length; i++) {
        var c = list[i];
        if (c && "focus" in c) return c.focus();
      }
      if (self.clients.openWindow) return self.clients.openWindow("./");
      return null;
    })
  );
});
