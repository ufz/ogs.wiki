```{py}
#!/usr/bin/python

import sys
import subprocess
import shlex

if len(sys.argv) != 2:
    sys.stderr.write("Usage: {} OGS_LOG_OUTPUT_FILE\n".format(sys.argv[0]))
    sys.exit(1)

in_file = sys.argv[1]

cumulative_values = {}
max_cat_length = 0

proc = subprocess.Popen(
        '''grep -F '[time]' {} | sed -e 's_^.*[[]time[]] \([^0-9#]*\) .*took \([^ ]*\) s.*$_\\2 \\1_' ''' \
                .format(shlex.quote(in_file))
        , shell=True, stdout=subprocess.PIPE)

for line in proc.stdout:
    t, cat = line.decode("utf-8").strip().split(maxsplit=1)
    t = float(t)

    if cat in cumulative_values:
        p = cumulative_values[cat]
        np = (p[0] + t, p[1] + 1)
        cumulative_values[cat] = np
    else:
        cumulative_values[cat] = (t, 1)
    if len(cat) > max_cat_length:
        max_cat_length = len(cat)

for k, (t, count) in sorted(cumulative_values.items(), key=lambda p: p[1][0], reverse=True):
    print(("{:6} times {:" + str(max_cat_length) + "} took in total {} s").format(count, k, t))

```