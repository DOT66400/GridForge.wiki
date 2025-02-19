# Welcome to the GridForge Wiki

GridForge is a powerful and intuitive tool designed to **quickly prototype and create maps** in Unity. With a user-friendly interface and robust features, you can easily build and edit maps for your projects.

---

## 📌 Opening the Tool

GridForge is available as an editor window in Unity. To open it, navigate to:

```plaintext
Map Editor → Map Editor Menu
```

![GridForge Menu](https://github.com/user-attachments/assets/69d12ad8-3c85-4d91-a85f-5d638f9ef0d1)

This menu allows you to choose between:
- **Room Editor** 🏠
- **Props Editor** 🎭

---

## 🏗 Using the Room Editor

To start, select a chunk, and the following window will appear:

![Room Editor](https://github.com/user-attachments/assets/b6399c06-5abf-47b7-934d-5843a26c84fe)

### ✨ Features and Controls

1. **Floor Edition**: When `ON`, the left mouse button removes the floor, and the middle mouse button removes the roof of the hovered cell in the grid.
2. **Grid Height**: Determines the number of floors (stages) in the building.
3. **Recompute Map**: Refreshes the grid display if the map composition is not showing correctly. Useful after script compilation or exiting play mode.
4. **Recompute AI NavMesh**: Automatically generates a navigation mesh for humanoid AI on all building stages.
5. **Current Stage**: A horizontal slider that allows you to switch between floors, from `1` to your defined "Grid Height" value.
6. **Cell Grid**: Displays a `15 x 15` grid, where each cell represents a `2x2m` area. Clicking on a cell creates a room at that location, which adapts to its surrounding cells.

> [!NOTE]
> Cells also adapt to grids of other chunks. Chunks are primarily used for optimization.

7. **Right Clicking**: Opens a contextual menu with the following options:

```plaintext
Remove or put back -> Floor/Roof
Focus on Object
Modify Stage
Room Connector
```

> [!TIP] 
>For "Modify Room": Initially places you in a top-down view, but pressing `F` switches to an isometric view, and pressing `G` resets the view.

> [!NOTE] 
>For "Room Connector": Select a start position, then choose another position on the grid. This allows you to either remove a portion of the floor/roof in the selected area or create a new room covering all possible cells between these positions.

---

## 🎭 Using the Props Editor

> [!TIP]
> Access the Props Editor by middle-clicking on a cell or selecting `Modify Room` from the right-click menu.

🚧 **This part of the tool is still under development!** 🚧

---

## 🏗 Modify a Cell in the Cell Modifier

![Cell Modifier](https://github.com/user-attachments/assets/d473956b-6a0c-41a9-b9d4-94dd9d3a1928)

🚧 **This feature is still in progress!** 🚧

The cell modifier tool allows you to:
- Add **poles** to a cell.
- Force placement of **walls/barriers**.
- Ensure a cell remains **empty**.
- View the cell in a **3D viewport**.
- Rotate the cell to adjust placement.
- Add **stairs** (up to 3 cells in depth) with adjustable rotation.

---

Stay tuned for updates as we continue to improve GridForge! 🚀