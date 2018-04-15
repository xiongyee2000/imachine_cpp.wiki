# SCXML Converter
SCXML Converter is a tool to convert a SCXML formatted state machine into I-Machine Framework compliant state machine definition (i.e. C++ class).
Note because of the design of I-Machine, only states/transitions/events shall be converted. All actions defined in the SCXML shall be ignored at conversion time, and shall be customized by the user at later phase.
# 