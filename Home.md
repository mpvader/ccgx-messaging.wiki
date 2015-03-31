# CCGX Messaging

To discuss, you are welcome to edit this page, and just add content at the bottom, or add new pages to the wiki.

## Existing situation
- Internally, the CCGX uses D-Bus to share data. See http://www.victronenergy.com/live/open_source:ccgx:start for an overview.
- To send data to the VRM database, it uses HTTP POST requests to the VRM Database API, at the configured log interval. And on top of that, certain events cause it to send an extra request. For example when a Multi changes from Absorption to Invert. This whole mechanism (vrmlogger -> vrm-log-backend) is one way. It sends a snapshot of all running values (voltages/currents/etc). Configuration values (firmware version/productid) and historic values (BMV-Lowest voltage/BMV-highest voltage/etc) are only sent when changed.
- Lately, some use cases made us implement bidirectional communication:
  - Remotely perform firmware updates: sit behind your PC in Guatemala, and update an MPPT that is connected to a CCGX in the Netherlands.
  - Have live updates in a webbrowser or the [VRM App](https://github.com/victronenergy/apps_vrm_ios). Since the HTTP POST requests have a minimum interval of one minute, it will never look real time to a user. Pubsub is perfect to have the webbrowser/app subscribe to the right channel, and have updates every second. 
  - Remotely configure devices.
- Obviously a direct connection between the PC in Guatemala and the CCGX in NL is difficult, so a middle man is necessary. We chose publish/subscribe with a broker in the middle, and then a solution that we were familiar with from an earlier project: Pubnub. Pubnub is a commercial, hosted Publish/subscribe broker running its own protocol. See www.pubnub.com for more information.

## Existing situation, possible improvements
- The HTTP post requests can generate quite a high data consumption, which is a problem for users in remote areas, using satellite uplinks for example. And, when moving over to HTTPS, data consumption will increase even further.
- Pubnub doesn't really fit the profile:
  - it is commercial, not free. Does not match our CCGX / open source / community philosophy.
  - it is hosted: cannot be used on networks that are not connected to internet (intranet-use-case). Image for example a boat, with phones/tablets and a CCGX
- Security handling in our Pubnub implementation has been done in the client. It would be much better/cleaner to use the broker for authentication, topic-ACLs, etc. 


## Optional solutions - protocols
My idea is to stick with pubsub for the bidirectional communication. And perhaps we can also move the vrmlogger functionality to a pubsub solution. Run a broker locally on the ccgx to cater for the intranet-use-case. And then possibly bridge it to a public broker, either cloud hosted or hosted ourselves.

- MQTT protocol, with brokers such as mosquitto, HyveMQ and many others
- WAMP protocol, with bokrers such as crossbar.io as a possible solution

### Topic structure
/[vrmportalid]/name any topic here

For example
/847e40669664/LiveUpdates

### Security
Several topics:
- Encryption

#### Authentication, including ACLs on topics
Levels in mind are:
  - View : view data only
  - Operator : view and operate (turn on/off etc) <- or is this too fine grained? At first at least leave space for it.
  - Owner : view and do basic control / configuration
  - Dealer : do firmware updates / change configuration etc.
  - Superuser :  <- not sure if this is needed, at least leave space.

Configuration is done in the VRM Database. TODO: how to do this on the intranet-use-case?

## Interesting reads
- To leisurely read up on MQTT, read the excellent series on http://www.hivemq.com/mqtt-essentials-wrap-up/.
- WAMP vs MQTT: http://wamp.ws/compared/
- mqtt/dbus basic project for on CCGX: https://github.com/mpvader/dbus-mqtt

## Discussion
 feel welcome to add your input here.
