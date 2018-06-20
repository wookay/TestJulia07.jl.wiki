```
# code from http://kevindriscoll.org/projects/ccswg2012/fool_on_a_hill.html


# OCTAL CODES FOR NOTES
# ---------------------
octal_notes ="""
C   252
C#  240 LOW OCTAVE
D   230
D#  220
E   211
F   200
F#  172
G   162
G#  154
A   146
A#  140
B   132

C   125
C#  120 MIDDLE OCTAVE
D   114
D#  110
E   105
F   100
F#  075
G   071
G#  066
A   063
A#  060
B   055

C   053
C#  050 HIGH OCTAVE
D   046
D#  044
E   042
F   040
F#  036
G   034
G#  033
A   031
A#  030
B   026
C   025
"""
# Q   002 Note; This is the quietest of the data notes.
#               It can be used for spaces and rests.
#               You may also like to put a number of
#               these quiet 'notes' at teh end of the
#               music data, to give a space between playings.


# Data For "THE FOOL ON THE HILL" Beatles
# Address Data    Address Data 
# ------- ----    ------- ----
octal_data = """
040     105     120     055
041     105     121     053
042     125     122     071
043     100     123     066
044     071     124     100
045     063     125     071
046     063     126     071
047     063     127     100

050     071     130     071
051     063     131     066
052     055     132     066
053     053     133     071
054     053     134     100
055     055     135     100
056     071     136     100
057     063     137     071

060     046     140     066
061     046     141     060
062     046     142     060
063     071     143     066
064     063     144     071
065     046     145     066
066     046     146     066
067     053     147     060

070     042     150     053
071     046     151     046
072     046     152     046
073     063     153     046
074     071     154     046
075     063     155     044
076     053     156     046
077     053     157     053

100     063     160     053
101     053     161     053
102     071     162     053
103     063     163     053
104     063     164     002
105     071     165     002
106     063     166     002
107     046     167     377

110     046     
111     046
112     053     
113     042
114     053     
115     046
116     046     
117     053
"""

using MIDI

function load_octal_notes(octal_notes)::Dict{UInt8, MIDI.Note}
end

function load_octal_data(octal_data)::Vector{MIDI.Note}
end

```