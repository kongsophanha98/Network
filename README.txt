SE026 Lab 8 resources

1 Extract the whole ZIP. Keep addressing-lab.html and addressing.js together.
2 Read the instruction PDF and save a working copy of worksheet.txt.
3 Calculate a four-block plan before using Check plan.
4 Complete ONE implementation path: offline workbench or Packet Tracer.

Offline workbench
Open addressing-lab.html in a current Edge or Chrome browser. It works without Internet or Python. Enter the plan, interface addresses, PC prefixes/gateways and both remote routes from your worksheet. Router interface prefixes come from the plan. Read the calculated masks/ranges and any validation messages. Run local tests before the remote exchange. Save a working baseline in the page before faults; the baseline is lost on reload, so keep your worksheet.

Packet Tracer
Use packet-tracer-guide.txt for the full device/port map, substitution-based CLI steps and verification. It does not rely on the shared older two-LAN guide. There is no supplied preconfigured .pkt solution: build the six-device topology using your own plan. Packet Tracer must already be available for this path.

Files
addressing-lab.html       offline interface for plan checks and packet-path experiments
addressing.js             local calculation and model logic
worksheet.txt             blank plan, settings, tests, growth and IPv6 responses
packet-tracer-guide.txt   complete alternate implementation walkthrough
README.txt                these directions

Scope
Counts include gateway interfaces: LAN A 60, LAN B 30, LAN C 12, transit two under /30. Only A/B/transit are implemented. Growth of B to 40 and IPv6 are reasoning tasks. The model assumes operational links and neighbour resolution, with no real packets, NAT, filtering, dynamic routing or application authorization. Label model results correctly. Teacher answers and completed configurations are not in this ZIP.

Practical handover: complete G after A-F. practical-handover.txt matches this task in the updated PDF; record answers in worksheet.txt.
