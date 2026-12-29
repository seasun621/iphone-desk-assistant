# An AI Desk Assistant That Charges Your iPhone and Keeps You Updated

**Technical guide** · Product concept · Proposed design

## [01 · What the phone and the dock each contribute](https://seasun621.github.io/iphone-desk-assistant/en/#1)

*The dock measures the room. The iPhone adds the student’s schedule and decides what to show.*

### Inside the dock

An SHT31 sensor measures temperature and relative humidity. A BH1750 sensor measures ambient light. A small contact switch detects when the phone rests in the cradle. An ESP32-S3 board collects these readings. A separate wireless charging module powers the phone.

### How the readings reach the phone

The user links the app to their dock once. The board sends time-stamped readings over Wi-Fi to a server, and the app requests readings for that dock. Charging and data transfer work independently. Calendar entries and personal notifications stay on the phone in this design.

### Why this matters

A student can see the room conditions and the next class together. When they take their phone to class, the same sensors can keep recording at home.

[Project BEE · kit](https://shain1912.github.io/life-agent-makeathon-ot/#14) · [Seeed · ESP32-S3](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/) · [Sensirion · SHT31](https://sensirion.com/products/catalog/SHT31-DIS-B) · [ROHM · BH1750](https://docs.rs-online.com/f199/0900766b81539909.pdf)

## [02 · What appears when the phone is docked](https://seasun621.github.io/iphone-desk-assistant/en/#2)

*The morning display combines three sources of information, each with a different job.*

### Dock and charging status

The contact switch records when the phone arrives. A compatible charging module starts wireless charging. The app uses the iPhone’s own battery reading for the 76% shown on the slide. The switch alone cannot confirm charging.

### Time, calendar and room readings

At 08:30, the iPhone supplies the time and the next calendar event, Data Structures at 10:00. The dock supplies the room temperature of 24°C and relative humidity of 45%. The app shows when the last reading arrived if it might be out of date.

### What the user sees

With StandBy enabled, a locked iPhone can show selected widgets while charging sideways and stationary. The full layout on the slide is a proposed app screen. The user may need to unlock the phone and open the app to see it.

[Apple · StandBy](https://support.apple.com/en-us/guide/iphone/iph878d77632/27/ios/27) · [Apple · Widgets](https://developer.apple.com/documentation/widgetkit/developing-a-widgetkit-strategy) · [Apple · Battery](https://developer.apple.com/documentation/uikit/uidevice/batterylevel) · [Apple · Unlocking](https://support.apple.com/en-us/guide/shortcuts/apd07c25bb38/ios)

## [03 · When a humidity reading becomes useful](https://seasun621.github.io/iphone-desk-assistant/en/#3)

*A short history helps the assistant distinguish a passing dip from sustained dry air.*

### What the sensor measures

The SHT31 measures temperature and relative humidity near the desk. In this example the dock records a reading every minute. At 09:10, the temperature is 24°C and humidity is 34%.

### How the app decides

The student has chosen a threshold of 40% and a delay of 20 minutes. The app checks the readings from 08:50 to 09:10. If samples are missing, it waits for enough evidence before describing the entire period as dry.

### What the user sees

If humidity stays below the selected level, the app suggests using a humidifier once. A simple time rule handles this decision. The student chooses whether to act. These settings are personal preferences.

[Sensirion · SHT31](https://sensirion.com/products/catalog/SHT31-DIS-B) · [Seeed · ESP32-S3](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/)

## [04 · How the lamp suggestion works](https://seasun621.github.io/iphone-desk-assistant/en/#4)

*The user picks a comfortable reading level and keeps the final say over the lamp.*

### What the sensor measures

The BH1750 measures light at the dock in lux. The user saves a reference reading when the desk feels comfortable for reading. That gives the app a baseline for this particular desk.

### How the iPhone controls the light

When the light stays below the saved level, the app offers to turn on the lamp. A tap sends a command through HomeKit to a compatible lamp the user has set up in Apple Home. The app checks the lamp’s reported state before showing it as on.

### When to stay quiet

The user can pause suggestions while watching a movie. Without a connected lamp, the app can still tell the student that the desk has become darker.

[ROHM · BH1750](https://docs.rs-online.com/f199/0900766b81539909.pdf) · [Apple · HomeKit](https://developer.apple.com/documentation/homekit)

## [05 · Why the clock gives way to the next class](https://seasun621.github.io/iphone-desk-assistant/en/#5)

*The most useful detail changes as the student gets closer to leaving.*

### Where the information comes from

The phone supplies the time. With permission, the app reads the class name, start time and location from the calendar using EventKit. The student can also type in a timetable. This feature needs no additional sensor.

### When the screen changes

The student chooses a 20-minute reminder. For a 10:00 class, the open app switches to the class view at 09:40. When the app is closed, a scheduled notification can provide the reminder, subject to the user’s settings.

### What the user sees

The dashboard now emphasizes the remaining 20 minutes and Engineering 301. For an online class, the same space could show the meeting link. A sound plays only if the student has allowed it.

[Apple · Calendar access](https://developer.apple.com/documentation/eventkit/accessing-the-event-store) · [Apple · Notifications](https://support.apple.com/en-us/108781)

## [06 · How a long notice becomes a room change](https://seasun621.github.io/iphone-desk-assistant/en/#6)

*The assistant compares the new information with what the student already expects.*

### What the phone receives

The calendar says Data Structures meets in Engineering 301. A new class notice says today’s 10:00 session will take place in Engineering 402. The assistant needs the notice text and the original calendar entry to make the comparison.

### How it matches the notice

In iOS 27, users can set up a Shortcuts automation for notifications from a selected app. When text is available, the assistant checks the course, date and time. An on-device model on a supported phone can extract the updated room. A student can also paste a notice manually.

### How it handles uncertainty

The screen highlights 301 to 402 only when the match is clear. For KakaoTalk, the design can use text passed through permitted new notifications. It cannot retrieve an entire chat history. If details are missing or a change is tentative, the app points the student to the original message.

[Apple · Shortcuts in iOS 27](https://support.apple.com/en-us/149045) · [WWDC26 · Shortcuts](https://developer.apple.com/videos/play/wwdc2026/310/) · [Kakao · Messaging API](https://developers.kakao.com/docs/en/kakaotalk-message/rest-api) · [Apple · On-device models](https://support.apple.com/guide/shortcuts/use-apple-intelligence-in-shortcuts-tpg3vrvwmclv/ios)

## [07 · What continues while the phone is away](https://seasun621.github.io/iphone-desk-assistant/en/#7)

*The dock keeps the room history. The phone handles personal updates separately.*

### What the switch tells us

The contact switch opens at 09:45 when the student lifts the phone. The board records the time of removal. The switch cannot tell whether the student has left the building or simply picked up the phone.

### How readings survive the gap

The powered dock keeps sending time-stamped temperature, humidity and light readings over Wi-Fi. An optional microSD card can buffer readings during a network outage. The phone handles permitted alerts on its own, so private message text never needs to pass through the dock.

### Why the history matters

The app can skip a recap after a brief pickup. After a longer absence, it can show what happened between removal and return, including changes that a single reading would miss. Gaps in the record remain visible.

[Seeed · ESP32-S3](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/) · [Seeed · microSD](https://wiki.seeedstudio.com/xiao_esp32s3_sense_filesystem/) · [WWDC26 · Shortcuts](https://developer.apple.com/videos/play/wwdc2026/310/)

## [08 · How the evening recap comes together](https://seasun621.github.io/iphone-desk-assistant/en/#8)

*The goal is to help the student decide what to do with the next half hour.*

### Which period to summarize

The switch closes again at 18:30. The dock records the new event, and wireless charging resumes. The time since the phone was lifted at 09:45 is eight hours and 45 minutes. The student unlocks the phone to view private details.

### What goes into the three lines

The app calculates peak and recent humidity from the dock’s readings. It extracts confirmed tasks from permitted team updates and adds the next calendar event. The example shows a peak of 68%, a current reading of 52%, a draft due at 20:00 and a call at 19:00.

### What the student can do next

Six updates have yielded one clear task. With 30 minutes before the call, the student can review the draft now and use the meeting to resolve outstanding points before the deadline.

[Apple · Calendar access](https://developer.apple.com/documentation/eventkit/accessing-the-event-store) · [Apple · On-device models](https://support.apple.com/guide/shortcuts/use-apple-intelligence-in-shortcuts-tpg3vrvwmclv/ios) · [Apple · StandBy](https://support.apple.com/en-us/guide/iphone/iph878d77632/27/ios/27)

