The CANdle subsystem is a bit different from other subsystems. This is a suggestion for how we can build an indicator system using the CANdle.

Each subsystem will have a corresponding LED subsystem. Each LED Subsystem will watch for changes in the subsystem state, then update the CANdle subsystem with the change of state. The CANdle subsystem manages the CANdle and directly.

Use the Agitator subsystem as an example. 

1. Reserve a range of LEDs on the CANdle for the Agitator (just like a motor ID).
2. Create an AgitatorLEDs subsystem class. 
3. Define the LED animations or solid colors in the AgitatorLEDs subsystem that are needed for the Agitator states. For example Red for agitator off and green for agitator on. 
4. In the periodic method for the AgitatorLED subsystem, check of the state of the Agitator has changed. If the state has changed then send the new color to the CANdle subsystem.

The CANdle subsystem can accept any of the Animation types or SolidColor class instances. Unfortunately, a separate method is needed for each of the Animation types and SolidColor. This includes:

1. SolidColor
2. EmptyAnimation
3. ColorFlowAnimation
4. FireAnimation
5. LarsonAnimation
6. RainbowAnimation
7. RgbFadeAnimation
8. SingleFadeAnimation
9. StrobeAnimation
10. TwinkleAnimation
11. TwinkleOffAnimation

That's 11 methods that are all the same except for the type of animation.

For example:

```java
public LEDs(SolidColor leds) {
  m_Candle.setControl(leds);
}
```

The CANdle subsystem will be responsible for setting the configuration of the CANdle as well as passing through the LED settings. For example, for the LED strip that we are currently using, configuration might look like:

```java
  static final int kCandleID = 1; // kCandleID might go in Constants.
  private CANdle m_Candle = new CANdle(kCandleID);

  /** Creates a new candle. */
  public Candle() {
    m_Candle
        .getConfigurator()
        .apply(new LEDConfigs().withStripType(StripTypeValue.GRB).withBrightnessScalar(1.0));
        // Our strip type is GRB.
  }
```

Note that the CANdle subsystem does not need a periodic. The LEDs will always remain at the last setting.
