# Welcome to Lynn's Python playground!

## matplotlib
Example: sin-cos function plot
```Python
# Import everything from matplotlib (numpy is accessible via 'np' alias)
from pylab import *

# Create a new figure of size 8*6 points, using 80 dots per inch
figure(figsize=(8, 6), dpi=80)

# Create a new subplot from a grid of 1*1
subplot(1, 1, 1)

X = np.linspace(-np.pi, np.pi, 256, endpoint=True)
C, S = np.cos(X), np.sin(X)

# Plot sine using green color with a continuous line of width 1 (pixels)
plot(X, S, color='green', linewidth=1.0, linestyle='-', label='sine')
plot(X, C, color='blue', linewidth=1.0, linestyle='-', label='cosine')

# some key points 
t = 2*np.pi/3
plot([t, t], [0, np.cos(t)], color='blue', linewidth=2, linestyle='--')
scatter([t, ], [np.cos(t), ], 50, color='blue')
annotate(r'$cos(\frac{2\pi}{3})=-\frac{1}{2}$',
         xy=(t, np.cos(t)), xycoords='data',
         xytext=(-90, -50), textcoords='offset points', fontsize=16,
         arrowprops=dict(arrowstyle="->", connectionstyle="arc3,rad=.2"))

plot([t,t],[0,np.sin(t)], color ='red', linewidth=2.5, linestyle="--")
scatter([t,],[np.sin(t),], 50, color ='red')
annotate(r'$sin(\frac{2\pi}{3})=\frac{\sqrt{3}}{2}$',
         xy=(t, np.sin(t)), xycoords='data',
         xytext=(+10, +30), textcoords='offset points', fontsize=16,
         arrowprops=dict(arrowstyle="->", connectionstyle="arc3,rad=.2"))

# Set x limits
# xlim(-4.0, 4.0)
xlim(X.min()*1.1, X.max()*1.1)

# Set y limits
# ylim(-1.0, 1.0)
ylim(C.min()*1.1, C.max()*1.1)

# Set x ticks
# xticks(np.linspace(-4, 4, 9, endpoint=True))
xticks([-np.pi, -np.pi/2, 0, np.pi/2, np.pi], [r'$-\pi$', r'$-\pi/2$', r'$0$', r'$+\pi/2$', r'$+\pi$'])

# Set y ticks
# yticks(np.linspace(-1, 1, 5, endpoint=True))
yticks([-1, -1.0/2, 0, 1.0/2, 1.0], [r'$-1.0$', r'$-0.5$', r'$0.0$', r'$+0.5$', r'$+1.0$'])

ax = gca()
ax.spines['right'].set_color('none')
ax.spines['top'].set_color('none')
ax.xaxis.set_ticks_position('bottom')
ax.spines['bottom'].set_position(('data', 0))
ax.yaxis.set_ticks_position('left')
ax.spines['left'].set_position(('data', 0))

legend(loc='upper left')
# Save figure using 72 dots per inch
savefig("cos_sin.png", dpi=72)
```
