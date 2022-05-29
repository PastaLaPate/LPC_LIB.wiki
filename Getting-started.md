## Get it

With gradle

```gradle
allprojects {
	repositories {
		maven { url 'https://jitpack.io' }
	}
}
dependencies {
	implementation 'com.github.PastaLaPate:LPC_LIB:v0.1.0'
}
```

With maven

```xml
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>

<dependency>
  <groupId>com.github.PastaLaPate</groupId>
  <artifactId>LPC_LIB</artifactId>
  <version>v0.1.0</version>
</dependency>
```

## Create a launchpad

To use this lib you need a launchpad and know what is the midi port !

```java
public class Main {
    public static void main(String[] args) throws MidiUnavailableException, BuilderFailedException, InvalidMidiDataException {
        Launchpad.LaunchpadBuilder launchpadBuilder = new Launchpad.LaunchpadBuilder();

        MidiDevice inputDevice = Launchpad.LaunchpadBuilder.autodetect("MIDI DEVICE EXAMPLE : MIDIIN2 (LPX MIDI)");
        MidiDevice outputDevice = Launchpad.LaunchpadBuilder.autodetect("MIDI DEVICE EXAMPLE : MIDIOUT2 (LPX MIDI)");

        Launchpad lp = launchpadBuilder
                .withInputMidiDevice(inputDevice)
                .withOutputMidiDevice(outputDevice)
                .build();
    }
}
```

Congratulation ! You have create a launchpad !

## Use Launchpad

### Create a listener

In this lib you can create a listener !

To use this possibility you must use the interface ``LaunchpadListener``

```java        
lp.setListener(new LaunchpadListener() {
   @Override
   public void PadPressed(Pad pad) {
     System.out.println(pad.getNote());
   }

   @Override
   public void PadReleased(Pad pad) { 
     System.out.println(pad.getNote());
   }
        
});
```

### Light a pad

To light a pad you need know the note of pad.

```java
Pad.getPads().get(note example : 36)
```
