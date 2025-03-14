# What is `period` in TDD configuration?
In 5G NR, the configuration of transmission periods, slot durations, and frame structures are deeply intertwined with the chosen numerology, which is defined by the subcarrier spacing (SCS). The relationship between numerology, SCS, and slot durations is fundamental to understanding how you can set the `period` parameter for different transmission schedules.

### Understanding Numerology and Subframe Duration

Numerology in 5G NR is identified by a scaling factor `µ`, which defines the subcarrier spacing (SCS) and thus affects the duration of slots within a radio frame:

- **Numerology 0 (`µ = 0`)**: 15 kHz SCS, 1 ms slot duration
- **Numerology 1 (`µ = 1`)**: 30 kHz SCS, 0.5 ms slot duration
- **Numerology 2 (`µ = 2`)**: 60 kHz SCS, 0.25 ms slot duration
- **Numerology 3 (`µ = 3`)**: 120 kHz SCS, 0.125 ms slot duration

A frame in NR is always 10 ms, which is consistent across all numerologies. Each frame is divided into subframes/slots depending on the numerology.

### Setting the Period Parameter

If you set the `period` parameter to 1 ms with numerology 1 (30 kHz SCS), this implies that you want the TDD configuration pattern to repeat every 1 ms, which corresponds to 2 slots (since each slot is 0.5 ms in numerology 1). This is perfectly valid and implies a very dynamic TDD configuration where uplink and downlink configurations can change every millisecond.

If the `period` is set to 5 ms in the same numerology, it implies the pattern repeats every 10 slots (5 ms / 0.5 ms per slot = 10 slots). This is less dynamic and may suit scenarios where frequent switching between uplink and downlink is less desirable.

### Possible Period Values on Amarisoft Callbox

Amarisoft Callbox allows setting the period to specific values like [0.5, 0.625, 1, 1.25, 2, 2.5, 3, 4, 5, 10] ms. These values provide flexibility in how dynamically the TDD pattern can switch between uplink and downlink. Each of these values reflects different possible TDD configurations that could be useful in various testing scenarios or specific deployment requirements:

- **Values like 0.5, 0.625, 1.25, 2.5, etc.,** are fractions of the base 10 ms frame and allow fine-grained control over TDD patterns. These configurations can be used to closely emulate real-world deployment scenarios where the ratio of uplink to downlink varies significantly.
- **Values like 1, 2, 3, 4, etc.,** are more straightforward as they represent a simple division of the 10 ms frame. They allow patterns to repeat more frequently within the frame, which can be useful for scenarios requiring balanced or specialized uplink/downlink distributions.

The ability to set these specific periods in Amarisoft Callbox likely reflects its capacity to simulate a wide variety of network conditions and to offer network researchers and developers the flexibility to experiment with various frame structures that could be seen in real deployments or proposed in future standards enhancements.

# What switching pattern in our scenario?
For your scenario, where you have a consistent type of traffic (large UDP uploads and small TCP downloads like pings), maintaining a stable and predictable TDD configuration (period) would likely be more beneficial than dynamically changing it. Here's why:

# So when i don't want flexible slots i can specify 1 slot for dl and 8 for ul (in the case of amarisoft where all is summed to 9), what gives me 100% of slots used, and 0 symbols both for ul and dl? Thanks to that, even if i didn't assign symbols all the symbols in ul/dl slots will be assigned respectively?

Yes, your understanding is correct! If you configure the slot allocation in such a way that all the available slots are designated as either uplink (UL) or downlink (DL) without specifying any symbols for flexibility or partial use within those slots, then all the symbols within those assigned slots will inherently follow the assigned direction of each slot. Here’s how it would work based on your description:

### Slot and Symbol Allocation:

1. **Complete Slot Allocation**:
   - **Without Flexible Slots**: If you assign slots specifically as UL or DL and do not specify any symbols for flexible use, then each slot fully serves the designated purpose (either UL or DL). For instance, assigning 1 slot to DL and 8 slots to UL (summing to 9 out of 10 total slots) means:
     - The DL slot will use all of its symbols for downlink data.
     - The 8 UL slots will use all their symbols for uplink data.

2. **Symbol Usage**:
   - By not specifying symbols separately for UL and DL within these slots, you are essentially allowing the default allocation to apply, where all symbols in a UL-designated slot are used for UL transmissions, and similarly for DL. This approach simplifies the configuration and ensures that the entire capacity of each slot is dedicated to its assigned traffic direction.

# Why when I set symbols ul/dl 12 I dont have connection, but when they are summed to 12 its okay? 
The issue you're experiencing when specifying `dl_symbols` and `ul_symbols` as 12 each, while also designating slots for uplink and downlink, relates to how the available symbols within a slot are managed and how they interact with the total number of symbols available per slot based on the subcarrier spacing and cyclic prefix. 

### Understanding Slot and Symbol Constraints:

1. **Slot Structure in 5G NR**:
   - Each slot in a 5G NR frame typically contains 14 symbols if using a normal cyclic prefix. This number can vary slightly (like 12 symbols for an extended cyclic prefix), but 14 is the standard for normal conditions.
   - The total number of symbols in your period must fit within the structural constraints of the frame based on the Subcarrier Spacing (SCS) and cyclic prefix length.

2. **Configuration Constraints**:
   - When you assign `dl_symbols: 12` and `ul_symbols: 12` for each of the slots you have designated as DL and UL respectively, you are likely exceeding the total number of available symbols within each slot, or you are not leaving enough room for necessary guard periods between the uplink and downlink transitions.
   - **Guard Periods and Transition Buffers**: In TDD configurations, guard periods (also called guard intervals) are essential to prevent interference between uplink and downlink transmissions. These periods account for the time taken for the transmission direction switch at the radio interface. Not allocating these properly can lead to overlap and interference, causing connection issues.

### Correct Configuration:

- **Sum of Symbols**: When the symbols for uplink and downlink add up to 12 across the configuration, you are likely adhering to the structure of one slot containing 12 symbols, fitting within a normal cyclic prefix setup. This balanced allocation ensures that all available symbols are used effectively without exceeding slot capacities or violating guard period requirements.

- **Potential Misconfiguration**: Setting `dl_symbols` and `ul_symbols` to 12 each per slot might result in attempting to use 24 symbols per slot, which exceeds the standard capacity of a slot (14 symbols with normal cyclic prefix), leading to configuration errors or the base station being unable to schedule any transmissions effectively.
