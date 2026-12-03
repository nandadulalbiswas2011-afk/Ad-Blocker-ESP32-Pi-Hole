# Ad-Blocker-ESP32-Pi-Hole
This is a Pi-Hole made with ESP32.This Connects to your 2.4ghz WiFi Network and after connecting the Network, it block ads.To enter domains,you have to go to the web server.This is a black hole for ads.If you have any problem, please tell me.If you think this is too complicated,copy block by block and give to any AI.It will repair it.Other things are below.
Thank you.

Libraries:
- WiFi.h (built-in ESP32 core library)
- WiFiUdp.h (built-in ESP32 core library)
- WebServer.h (built-in ESP32 core library)

Hardware Components:
- ESP32 Original development board (ESP32-WROOM-32 DevKit)
- USB cable and 5V power supply
- 2.4 GHz Wi-Fi network

Source Code:

#include <WiFi.h>
#include <WiFiUdp.h>
#include <WebServer.h>
#include <vector>

const char* sta_ssid     = "YOUR_WIFI_SSID";
const char* sta_password = "YOUR_WIFI_PASSWORD";

const char* ap_ssid      = "ESP32-AdBlock-Setup";
const char* ap_password  = "12345678";

IPAddress upstreamDNS(1, 1, 1, 1);

WiFiUDP dnsServer;
WiFiUDP upstreamUDP;
WebServer webServer(80);

const unsigned int DNS_PORT = 53;
byte packetBuffer[512];

std::vector<String> blockList = {
  "doubleclick.net",
  "googleadservices.com",
  "adservice.google.com",
  "pagead2.googlesyndication.com",
  "analytics.google.com",
  "ads.tiktok.com",
  "telemetry.microsoft.com"
};

String cleanDomainInput(String raw) {
  raw.trim();
  raw.toLowerCase();

  if (raw.startsWith("https://")) raw = raw.substring(8);
  else if (raw.startsWith("http://")) raw = raw.substring(7);

  int slashIndex = raw.indexOf('/');
  if (slashIndex != -1) {
    raw = raw.substring(0, slashIndex);
  }

  raw.trim();
  return raw;
}

String parseDNSDomain(byte* buffer, int len) {
  String domain = "";
  int pos = 12;

  while (pos < len && buffer[pos] != 0) {
    int labelLen = buffer[pos];
    if (labelLen > 63 || (pos + labelLen) >= len) break;
    pos++;
    for (int i = 0; i < labelLen; i++) {
      domain += (char)buffer[pos++];
    }
    if (buffer[pos] != 0) domain += ".";
  }
  domain.toLowerCase();
  return domain;
}

bool isBlocked(const String& domain) {
  for (size_t i = 0; i < blockList.size(); i++) {
    const String& blockedDomain = blockList[i];
    if (domain == blockedDomain || domain.endsWith("." + blockedDomain)) {
      return true;
    }
  }
  return false;
}

void sendSinkholeResponse(IPAddress remoteIP, uint16_t remotePort, byte* request, int reqLen) {
  byte response[512];
  memcpy(response, request, reqLen);

  response[2] = 0x81;
  response[3] = 0x80;

  response[6] = 0x00;
  response[7] = 0x01;

  int pos = reqLen;

  response[pos++] = 0xC0;
  response[pos++] = 0x0C;

  response[pos++] = 0x00;
  response[pos++] = 0x01;

  response[pos++] = 0x00;
  response[pos++] = 0x01;

  response[pos++] = 0x00;
  response[pos++] = 0x00;
  response[pos++] = 0x00;
  response[pos++] = 0x3C;

  response[pos++] = 0x00;
  response[pos++] = 0x04;

  response[pos++] = 0;
  response[pos++] = 0;
  response[pos++] = 0;
  response[pos++] = 0;

  dnsServer.beginPacket(remoteIP, remotePort);
  dnsServer.write(response, pos);
  dnsServer.endPacket();
}

String buildWebPage(const String& statusMsg = "") {
  String html = "<!DOCTYPE html><html><head><meta name='viewport' content='width=device-width,initial-scale=1'>";
  html += "<title>ESP32 DNS Blocker</title>";
  html += "<style>body{font-family:Arial,sans-serif;max-width:600px;margin:24px auto;padding:0 16px;}";
  html += "input[type=text]{width:70%;padding:8px;font-size:16px;}button{padding:8px 14px;font-size:16px;}";
  html += ".msg{background:#eef7ee;padding:8px 12px;margin:10px 0;border-left:4px solid #2e7d32;}</style></head><body>";
  html += "<h2>ESP32 DNS Blocklist</h2>";
  html += "<p>Home Wi-Fi DNS IP: <b>" + WiFi.localIP().toString() + "</b></p>";
  html += "<p>ESP32 AP IP: <b>" + WiFi.softAPIP().toString() + "</b></p>";

  if (statusMsg.length() > 0) {
    html += "<div class='msg'>" + statusMsg + "</div>";
  }

  html += "<form method='POST' action='/add'>";
  html += "<input type='text' name='domain' placeholder='e.g. ads.example.com' required>";
  html += "<button type='submit'>Add</button>";
  html += "</form>";

  html += "<h3>Blocked Domains (" + String(blockList.size()) + ")</h3><ul>";
  for (size_t i = 0; i < blockList.size(); i++) {
    html += "<li>" + blockList[i] + "</li>";
  }
  html += "</ul></body></html>";
  return html;
}

void handleRoot() {
  webServer.send(200, "text/html", buildWebPage());
}

void handleAddDomain() {
  String statusMsg = "No domain provided.";
  if (webServer.hasArg("domain")) {
    String cleaned = cleanDomainInput(webServer.arg("domain"));
    if (cleaned.length() > 0 && cleaned.indexOf('.') != -1) {
      bool exists = false;
      for (size_t i = 0; i < blockList.size(); i++) {
        if (blockList[i] == cleaned) {
          exists = true;
          break;
        }
      }
      if (!exists) {
        blockList.push_back(cleaned);
        statusMsg = "Added to blocklist: " + cleaned;
      } else {
        statusMsg = "Already in blocklist: " + cleaned;
      }
    } else {
      statusMsg = "Enter a valid domain name (example: ads.example.com).";
    }
  }
  webServer.send(200, "text/html", buildWebPage(statusMsg));
}

void setup() {
  Serial.begin(115200);
  delay(1000);

  WiFi.mode(WIFI_STA);
  WiFi.setAutoReconnect(true);
  WiFi.begin(sta_ssid, sta_password);

  Serial.print("Connecting to home Wi-Fi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nConnected to Home Router!");
  Serial.print("Home Router DNS IP: ");
  Serial.println(WiFi.localIP());

  WiFi.mode(WIFI_AP_STA);
  WiFi.softAP(ap_ssid, ap_password);

  Serial.print("Broadcasting ESP32 Wi-Fi SSID: ");
  Serial.println(ap_ssid);
  Serial.print("ESP32 AP IP (for setup): http://");
  Serial.println(WiFi.softAPIP());

  dnsServer.begin(DNS_PORT);

  webServer.on("/", HTTP_GET, handleRoot);
  webServer.on("/add", HTTP_POST, handleAddDomain);
  webServer.begin();
}

void loop() {
  if (WiFi.status() != WL_CONNECTED) {
    static unsigned long lastReconnectAttempt = 0;
    if (millis() - lastReconnectAttempt > 5000) {
      lastReconnectAttempt = millis();
      Serial.println("[WARN] Home Wi-Fi disconnected. Reconnecting...");
      WiFi.reconnect();
    }
    return;
  }

  webServer.handleClient();

  int packetSize = dnsServer.parsePacket();
  if (packetSize > 0) {
    IPAddress clientIP = dnsServer.remoteIP();
    uint16_t clientPort = dnsServer.remotePort();

    int len = dnsServer.read(packetBuffer, sizeof(packetBuffer));
    if (len < 12) return;

    String domain = parseDNSDomain(packetBuffer, len);
    if (domain.length() == 0) return;

    if (isBlocked(domain)) {
      Serial.print("[BLOCKED] ");
      Serial.println(domain);
      sendSinkholeResponse(clientIP, clientPort, packetBuffer, len);
    } else {
      Serial.print("[ALLOWED] ");
      Serial.println(domain);

      upstreamUDP.beginPacket(upstreamDNS, 53);
      upstreamUDP.write(packetBuffer, len);
      upstreamUDP.endPacket();

      unsigned long startTime = millis();
      while (millis() - startTime < 1000) {
        int respSize = upstreamUDP.parsePacket();
        if (respSize > 0) {
          byte respBuffer[512];
          int respLen = upstreamUDP.read(respBuffer, sizeof(respBuffer));

          dnsServer.beginPacket(clientIP, clientPort);
          dnsServer.write(respBuffer, respLen);
          dnsServer.endPacket();
          break;
        }
      }
    }
  }
}


HOW TO USE:
1. Set sta_ssid and sta_password to your home Wi-Fi credentials, and set ap_ssid and ap_password (at least 8 characters) for the ESP32's own Wi-Fi network.
2. Upload the sketch to your ESP32 Original and open Serial Monitor at 115200 baud to note the Home Router DNS IP and ESP32 AP IP (192.168.4.1).
3. Connect your phone or PC to the ESP32's Wi-Fi network, open http://192.168.4.1 in a browser, and add domains (such as ads.example.com) to the blocklist.
4. Reconnect your phone or PC to your home Wi-Fi router, set its manual/static DNS server IP to the Home Router DNS IP, and browse to block listed domains.