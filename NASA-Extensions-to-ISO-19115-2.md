The NASA Earth Science Data and Information Service has extended ISO 19115-2 in several ways that addressed existing requirements in NASA metadata. These diagrams show those extensions in red:

![](https://github.com/ISO-TC211/19115-2Revision/blob/master/EOS_AcquisitionInformation.png)

![](https://github.com/ISO-TC211/19115-2Revision/blob/master/EOS_Lineage.png)

All sensors experience events during their lifetime that effect their performance. This is a generic requirement that may not be covered in other sensor models. A propose structure is shown here:
![](https://github.com/ISO-TC211/19115-2Revision/blob/master/EOS_SensorEventList.png)

After some discussion in the project committee the diagram was simplified. A couple of notes:

The attributes of SensorEventList that could be included in a citation were replaced by a citation.

There was consensus that this type of event history could apply to Platforms, Instruments, or Sensors and we agreed that a history property should be added to each of these objects (MI_Platform, MI_Instrument, and MI_Sensor).

There was a lot of discussion of the heavily overloaded term "Event" with mention of observation events (when instruments are turned on to observe some specific event) and sensor events which record when things break or change. We think these kinds of events are different, but not completely sure. The current MI_Event in 19115-2 seems like an observations event that is controlled as part of the operation of the event. There are two definitions of MI_Event in the standard:

1. "MI_Event, describes a significant event that occurred during data acquisition. An event can be associated with an operation, objective, or platform pass (Clause 6.2.2.5) and

1. identification of a significant collection point within an operation (Annex B).

MI_Event has an identifier, three codes (trigger, context, and sequence), and a dateTime, all of which are required.

The sensor events we are trying to include are generally (?) unplanned, need some explanation, and are associated with a platform, instrument or sensor.

These kinds of events can be important for platforms, instruments, and sensors. Perhaps the name **MI_InstrumentationEvent** would be more appropriate.

![](https://github.com/ISO-TC211/19115-2Revision/blob/master/MI_SensorEventList.png)

Third draft: the names of the classes were generalized and a couple of codes were added in response to request from Australia (Kate Roberts).

![](https://github.com/ISO-TC211/19115-2Revision/blob/master/InstrumentationEventV3.png)
