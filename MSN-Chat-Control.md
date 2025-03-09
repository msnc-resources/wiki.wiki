# The MSN Chat Control in an Early Developer Version of the MSNLD Chat Client

The MSN Chat control is an ActiveX Control designed for use in Web Browsers on Microsoft Windows.

The MSN Chat website originally noted the minimum requirements of MSN Chat as:
- A computer running Windows 95 or later.
- Internet Explorer 3.0 or later, or Netscape Navigator 3.0 or later.

Internet Explorer 3.0 was the first version of Internet Explorer capable of hosting ActiveX controls, although Netscape Navigator 2.0 was the first version capable of running NPAPI plugins, which the MSN Chat Control could be hosted in via a Microsoft NPAPI plugin that could host ActiveX controls.

---

## ChatCtls

The ChatCtls.cab was the original version of MSN Chat and appears to have very little modification from similar components developed for Microsoft Chat, although you can see similarities between this and the later chat controls. The cabinet contained not 1, but 4 individual components that were able to be used together with some client-side scripting required.

---

## MSN Chat Controls

### MSCCPr (Microsoft Chat Protocol Control)
- **CLSID**: `011FEE48-46DF-11D0-99CB-00C04FD64497`
- **Latest Version**: 2.1.0.0086

### MSNChatHistoryCtl
- **CLSID**: `C0B4D721-15FA-11D2-B838-00C04FA3426D`
- **Latest Version**: 1.0.0.0086

### MSNChatInputCtl (Microsoft Chat History Control)
- **CLSID**: `CC57309A-1753-11D2-B838-00C04FA3426D`
- **Latest Version**: 1.0.0.0086

### MSNChatMemberCtl (Microsoft Chat Member Control)
- **CLSID**: `CC573090-1753-11D2-B838-00C04FA3426D`
- **Latest Version**: 1.0.0.0086

---

## Download

### MSNChat10
- **Latest Version**: 1.1.3.086 - [Download](https://web.archive.org/web/20231206211713/https://web.archive.org/web/20060209200356if_/http://fdl.msn.com/public/chat/msnchat.cab)
- **CLSID**: `7944C497-34C7-11D3-B09C-00C04F612FF1`
- **IRCVERS**: IRCVERS IRC3 MSN-OCX!1.1.3.086

### MSNChat30
- **Latest Version**: 1.1.7.058 - [Download](https://web.archive.org/web/20231206211713/https://web.archive.org/web/20020204014752if_/http://fdl.msn.com/public/chat/msnchat3.cab)
- **CLSID**: `81361155-FAF9-11d3-B0D3-00C04F612FF1`
- **IRCVERS**: IRCVERS IRC5 MSN-OCX!1.1.7.058

### MSNChat40
- **Latest Version**: 2.03.0204.0801 - [Download](https://web.archive.org/web/20231206211713/https://web.archive.org/web/20020808050800if_/http://fdl.msn.com/public/chat/msnchat4.cab)
- **Previous Versions**:
  - 2.00.0105.2202 [Download](https://web.archive.org/web/20231206211713/https://web.archive.org/web/20010615134735if_/http://fdl.msn.com:80/public/chat/msnchat4.cab)
  - 2.00.0106.2701 [Download](https://web.archive.org/web/20231206211713/https://web.archive.org/web/20010801144732if_/http://fdl.msn.com:80/public/chat/msnchat4.cab)
  - 2.03.0109.2801 [Download](https://web.archive.org/web/20231206211713/https://web.archive.org/web/20020204021416if_/http://fdl.msn.com:80/public/chat/msnchat4.cab)
- **CLSID**: `e87a6788-1d0f-4444-8898-1d25829b6755`
- **IRCVERS**: IRCVERS IRC6 MSN-OCX!2.03.0109.2801

### MSNChat41
- **Latest Version**: 2.03.0204.3001 - [Download](https://web.archive.org/web/20231206211713/https://web.archive.org/web/20020630232807if_/http://fdl.msn.com/public/chat/msnchat41.cab)
- **CLSID**: `29c13b62-b9f7-4cd3-8cef-0a58a1a99441`
- **IRCVERS**: IRCVERS IRC6 MSN-OCX!2.03.0204.3001

### MSNChat42
- **Latest Version**: 7.00.0206.0401 - [Download](https://web.archive.org/web/20231206211713/https://web.archive.org/web/20150622204452if_/http://fdl.msn.com/public/chat/msnchat45.cab)
- **CLSID**: `7a32634b-029c-4836-a023-528983982a49`
- **IRCVERS**: IRCVERS IRC7 MSN-OCX!7.00.0206.0401

### MSNChat45 (Final)
- **Latest Version**: 9.02.0310.2401 - [Download](https://web.archive.org/web/20231206211713/https://web.archive.org/web/20150622204452if_/http://fdl.msn.com/public/chat/msnchat45.cab)
- **Previous Versions**:
  - 8.00.0211.1802 - [Download](https://web.archive.org/web/20231206211713/https://web.archive.org/web/20021204120911if_/http://fdl.msn.com:80/public/chat/msnchat45.cab)
  - 9.00.0305.1401 - [Download](https://web.archive.org/web/20231206211713/https://web.archive.org/web/20030623104353if_/http://fdl.msn.com:80/public/chat/msnchat45.cab)
- **CLSID**: `F58E1CEF-A068-4c15-BA5E-587CAF3EE8C6`
- **IRCVERS**: IRCVERS IRC8 MSN-OCX!9.02.0310.2401
- [MSNChat45 Interfaces](/msnc-resources/wiki/wiki/MSNChat45-Interfaces)

---

## MSNTV
- **Latest Version**: Unknown
- **Object ID**: IRCCtrl
- **CLSID**: `B491D1F9-3D98-4879-A9A4-E584BB8DF23C`
- **IRCVERS**: IRCVERS IRC5 MSNTV-TELCO!2.03.0202.1201

---

## IRCVERS LIST
- IRCVERS IRC3 MSN-OCX!1.1.3.086
- IRCVERS IRC3 MSN-OCX!2.1.7.058
- IRCVERS IRC5 MSN-OCX!1.1.7.058
- IRCVERS IRC5 MSN-OCX!2.03.0202.1201
- IRCVERS IRC6 MSN-OCX!2.02.0108.2201
- IRCVERS IRC6 MSN-OCX!2.03.0109.2801
- IRCVERS IRC7 MSN-OCX!7.00.0206.0401
- IRCVERS IRC7 MSN-OCX!8.00.0211.1802
- IRCVERS IRC8 MSN-OCX!9.02.0310.2401
- IRCVERS IRC5 MSNTV-TELCO!2.03.0202.1201