### Read this complete document <u>thorougly!!</u>

# Software versions
<ul>
<li><b>Ejabberd:</b> You'll need at least version 23.10 (you'll experience push and Omemo problems and other bugs on older versions).</li>
<li><b>Prosody:</b> You'll need at least version 0.12 and your community modules must be newer than August 2022.</li>
<li><b>Yunohost:</b> Since Yunohost 12, Metronome was removed, but Prosody can easily be installed.</li>
<li><b><u>Other server software:</u></b> <u>We don't support these, please use one listed above!</u></li>
<li><b>Metronome:</b> This software is abandoned or seriously understaffed. Many things (like Omemo) won't work. <u>Avoid when possible!</u></li>
</ul>
<b><u>Use backports for Debian to get recent enough versions and bugfixes!</u></b>

## eJabberd
**Suggested server version for more secure authentication (SASL2): 25.03 (or 24.12 on Debian, which includes all bugfixes needed)**

**Required modules:**
* mod_client_state
* mod_stream_mgmt
* mod_push
* mod_push_keepalive
* mod_mam
* mod_muc_occupantid

On small homeservers with < 100 users, consider setting the `wake_on_start` option of [mod_push_keepalive](https://docs.ejabberd.im/admin/configuration/modules/#mod_push_keepalive) to `true`. This will make sure a server restart doesn't disrupt MUC usage.

## Prosody
**Suggested modules for more secure authentication (SASL2), only available for prosody v0.13 and newer:**  
[Prosody blog-article about these modules](https://blog.prosody.im/fast-auth/)
* [mod_sasl_ssdp](https://modules.prosody.im/mod_sasl_ssdp.html)
* [mod_sasl2](https://modules.prosody.im/mod_sasl2)
* [mod_sasl2_bind2](https://modules.prosody.im/mod_sasl2_bind2)
* [mod_sasl2_sm](https://modules.prosody.im/mod_sasl2_sm)
* [mod_sasl2_fast](https://modules.prosody.im/mod_sasl2_fast)

**Suggested module for pushes in private groupchats if a Monal user isn't currently joined (after server restart etc.)**:
* [mod_muc_notifications](https://modules.prosody.im/mod_muc_notifications.html) This will make sure, server restarts don't disrupt groupchats.

**Required modules:**
* mod_smacks
* mod_mam
* mod_csi_battery_saver (**don't use mod_csi_simple, it is completely broken, see [issue 1986](https://issues.prosody.im/1986)!**)
* mod_cloud_notify
* mod_bookmarks

## Openfire
**Suggested server version for more secure authentication (SALS2): not supported yet**

**Required modules:**
* [Push Notification](https://www.igniterealtime.org/projects/openfire/plugin-archive.jsp?plugin=pushnotification) - for push notifications
* [Monitoring Service](https://www.igniterealtime.org/projects/openfire/plugin-archive.jsp?plugin=monitoring) - for MAM support, you'll loose messages without this
* [HTTP File Upload](https://www.igniterealtime.org/projects/openfire/plugin-archive.jsp?plugin=httpfileupload) - for file transfers

# Other settings (all servers)
These are settings you should consider for all servers.

## Session timeout
- Due to its push notification design, Monal has the tendency to login or resume rather a lot.
  Therefore, it is advised to **increase** the XEP-0198 session timeout to at least **24 hours** On Prosody, you should increase the `smacks_max_queue_size` to 2000 or 4000 as well, if you expect people to be in busy MUCs (groups or channels).

## Login
- **Increase** the allowed successful **logins per timeslot**, if you have adopted a ratelimit for these
- Enable SASL2 on your server if possible, see above

## CSI
- Make sure you have CSI (Client State Indication) enabled, this will greatly reduce your battery consumption by delaying messages not needed while the app is not in foreground (like typing notifications).
- **[mod_csi_batter_saver](https://modules.prosody.im/mod_csi_battery_saver.html)** on prosody (**don't use mod_csi_simple, it is completely broken, see [issue 1986](https://issues.prosody.im/1986)!**)
- **[mod_client_state](https://docs.ejabberd.im/admin/configuration/modules/#mod-client-state)** on ejabberd

## SRV records
Push notifications and general networking will work better, if you publish SRV records in DNS.
You **should** prefer TLS over StartTLS (*remember: this means setting a LOWER priority value for the `_xmpps-client` record*).
See XEP-0368 for details regarding the `_xmpps-client` record.

This is especially important in slow or unreliable (mobile) network conditions and improves the user experience and push notification reliability.  
Example:
```dns
_xmpps-client._tcp.example.net. 86400 IN SRV 5 0 5223 xmpp.example.net.
_xmpp-client._tcp.example.net. 86400 IN SRV 50 0 5222 xmpp.example.net.
```

## Other things to consider
- Use **valid** and **signed certs**!
- **Make sure that your server can talk Bidirectional to Monal's pushservers (s2s): eu.prod.push.monal-im.org**
- Make sure you have a module for **XEP-0198**, **XEP-0357** and **XEP-0313** activated and configured correctly, on prosody these modules are named **mod_smacks**, **mod_cloud_notify** and **mod_mam**.
- You can check if those modules are activated and usable by Monal by opening your account settings in Monal (Settings --> tap onto your account) and tapping onto the (i) icon in the server column.
  It should show all of these XEPs as supported.
- You can check if push is correctly supported by your server by opening Settings --> Notifications in Monal.
- While we still support TLS 1.2 we strongly recommend to enable **TLS 1.3** on the XMPP server.
- Ensure that your XMPP server is reachable via IPv4 **and IPv6** and your XMPP domain has an according A and AAAA record.
- See this issue, for common mistakes and solutions: https://github.com/monal-im/Monal/issues/696

## STUN / TURN
- Configure and announce at least one STUN or STUNS, at least one TURN server and optionally one or more TURNS servers.
- If you have a firewall configured on your TURN / STUN server allow UDP traffic accordingly.
- Your STUN and TURN server must be reachable by IPv4 **and IPv6**.