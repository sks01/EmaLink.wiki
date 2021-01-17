Lithium Polymer batteries can become bloated with usage. To prevent bloating, I've considered the following aspects when designing EmaLink:

* quality of cells: bad quality cells tend to bloat easier. I have changed several suppliers up to now to make sure I have good quality cells. For now, I have only seen 2 cells bloating, from a supplier I don't use anymore.
* charging current: the higher the charging current, the higher the probability of bloating. The charging circuit in EmaLinks is designed to use low current (~100mA for Micro/Standard, ~200mA for Maxx)
* discharging current: the power supply in EmaLink is over-engineered to reduce the instant current drawn from the cells (there are a lot of capacitors and coils for that purpose)
* flexible casing: just in case bloating occurs, I made cases flexible - rigid and tight cases would push too much the cell against the board and would increase the risk of a puncture that may result in fire/fumes