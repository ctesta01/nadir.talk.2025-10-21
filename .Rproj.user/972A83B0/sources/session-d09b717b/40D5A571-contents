# install.packages("rgl")  # if needed
library(rgl)

open3d(windowRect = c(100, 100, 800, 800))
rgl.clear()
axes3d(box = FALSE)


# --- Define the plane and triangle vertices ---
V <- rbind(
  c(1, 0, 0),
  c(0, 1, 0),
  c(0, 0, 1)
)

# --- Create a fine grid of points on the plane x+y+z=1, x,y,z>=0 ---
n <- 40
xy <- expand.grid(x = seq(0, 1, length.out = n),
                  y = seq(0, 1, length.out = n))
xy <- subset(xy, x + y <= 1)
z  <- 1 - xy$x - xy$y

# Optional color gradient for "neon glow"
col_fun <- colorRampPalette(c("#F9CA01", "#F1A60A", "#FB3400"))
cols <- col_fun(100)

# --- Plot base triangle ---
triangles3d(V, color = "#111133", alpha = 0.9, shininess = 100)

# --- Add glowing wireframe edges ---
lines3d(V[c(1, 2, 3, 1), ], lwd = 4, color = "#27AE06")
lines3d(V[c(1, 3), ], lwd = 4, color = "#27AE06")
lines3d(V[c(2, 3), ], lwd = 4, color = "#27AE06")

# --- Add grid lines inside the triangle (projected mesh) ---
# for (k in seq(0, 1, by = 0.05)) {
#   # lines parallel to x+y=const
#   subset <- subset(xy, abs(x + y - k) < 0.005)
#   if (nrow(subset) > 1) {
#     lines3d(subset$x, subset$y, 1 - subset$x - subset$y,
#             color = "#F587D4", alpha = 0.8)
#   }
# }

# --- Add small glowing vertex spheres ---
spheres3d(V, radius = 0.03, color = "#ffffff", emissive = TRUE)

# --- Lighting and aesthetic tweaks ---
rgl.bg(color = "#2C0200")  # background
light3d(specular = "#ffffff", viewpoint.rel = TRUE)
material3d(specular = "white", shininess = 20, emission = "#27AE06")


# --- Axes and viewpoint ---
decorate3d(xlab = "x", ylab = "y", zlab = "z", box = FALSE, axes = TRUE)
aspect3d(1, 1, 1)
rgl.viewpoint(theta = 35, phi = 25, fov = 60, zoom = 0.8)
