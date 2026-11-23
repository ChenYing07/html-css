# Responsive portfolio grid: my answers

## 1. Which element became the grid container?
project-grid became the grid container

## 2. Which elements became the grid items?
project-card featured and project-card became the grid items

## 3. Which rule makes the columns for wide screens?
In project-grid, grid-template-columns makes the columns for wide screens.

## 4. Which rule changes the layout for a browser window of medium width?
.project-grid{grid-template-columns:repeat(2, 1fr)} in @media(max-width:820px) changes the layout.

## 5. Which rule stops the featured card from making the phone layout too wide?
.project-card.featured {grid-template-columns: auto;} in @media(max-width:560px) stops it from making it wide.

