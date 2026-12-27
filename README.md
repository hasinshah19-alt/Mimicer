# Mimicer — Fabric 1.21.1 port

मूल mod: `themimic_er` 1.7.0 (Forge 1.20.1), लेखक Maximilian Cadentem, license MIT.

**स्थिति:** source code पूरा है, लेकिन अभी **compile या game में test नहीं हुआ**।

## JAR बनाना: फ़ोन से (GitHub)
1. github.com पर नया repository बनाएँ।
2. Add file → Upload files से `Mimicer-Fabric-source.zip` डालें (unzip न करें) और commit करें।
3. Add file → Create new file में नाम `.github/workflows/build.yml` लिखें, `build.yml` का पूरा text paste करें और commit करें।
4. Actions tab में "Build Mimicer" खोलें। Artifacts में `Mimicer-Fabric-1.21.1` download करें (zip के अंदर JAR है)।
5. लाल निशान आए तो `logs` artifact chat में भेजें।

## JAR बनाना: PC से
JDK 21 और Gradle 9.5.1 लगाकर project folder में `gradle build` चलाएँ। JAR `build/libs/Mimicer-Fabric-1.21.1.jar` में मिलेगा।

## Install
1. Minecraft 1.21.1 के लिए Fabric Loader (नया version) install करें। Java 21 चाहिए।
2. `mods` folder में ये तीन files रखें:
   - `Mimicer-Fabric-1.21.1.jar`
   - Fabric API (1.21.1 वाला, 0.116.x)
   - GeckoLib (Fabric 1.21.1, 4.9.2)
3. Multiplayer में ये server और हर player, दोनों के पास होनी चाहिए।

## Config और commands
- `config/themimic_er.properties` पहली बार चलाने पर बनती है; बदलाव अपने-आप लागू होते हैं।
- `/mimicer get_timer minecraft:overworld spawn`
- `/mimicer get_target minecraft:overworld`
- `/mimicer fast_forward minecraft:overworld 12000 0` (spawn timer आगे बढ़ाने के लिए)
- `/summon themimic_er:mimicer` या Spawn Egg

## Game में जाँचने की सूची
model और textures दिखना, चमकती आँखें, animations (चलना, भागना, रेंगना), आवाज़ें, घूरने पर रुकना, पीछा और हमला, भागना, दीवार चढ़ना, दरवाज़ा तोड़ना (Hard difficulty पर भी देखें), गुफा में प्राकृतिक spawn।

## मूल mod से अंतर
- Forge का per-world TOML config अब एक global `.properties` file है।
- तीनों mixins की जगह entity और navigation के overrides हैं।
- अपने network packet की जगह Minecraft का sound packet इस्तेमाल होता है।
- Depth Strider bonus अब `water_movement_efficiency` attribute से मिलता है।
- मूल client option `use_updated_textures` का कोई असर नहीं था, इसलिए हटा दिया।
- मूल की दो खामियाँ वैसी ही रखी हैं: सिर player की तरफ़ नहीं घूमता (bone का नाम `HEAD` है, code `head` ढूँढता है), और jar के साथ आया biome tag पढ़ा नहीं जाता (गलत namespace)।
