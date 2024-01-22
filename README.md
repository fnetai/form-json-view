# @flownet/form-json-view

The @flownet/form-json-view is built with React.js library and is a component that provides an interface to render, format, and display JSON data in an easy-to-understand, human-friendly, and interactive way.

## Main Purpose

The primary purpose of this component is to represent JSON data in a user-friendly format within an application. It uses `@flownet/react-layout-asya` for structuring the layout and `@uiw/react-json-view` for displaying the JSON data, delivering a clear, interactive, and comprehensible view of complex JSON structures.

## Main Functionality

After receiving JSON data as input property, it reproduces the JSON in a visual, structured, and collapsible format, where users can interact with different levels of data. This module initializes state variables for JSON data, the display of data types, and the level to which data is initially collapsed.

**Display Data Types:** The display of data types is regulated by the boolean `displayDataTypes`. If this flag is true, the data types of the JSON keys (boolean, string, etc.) are also displayed along with the keys and their values. It's false by default, meaning data types are not displayed initially.

**Collapsed:** The `collapsed` state determines the extent to which the data is collapsed initially when rendered. The user can interact with this collapsed view and expand it to see hidden keys.

### Styling

The JSON view has a fixed height and scrolling for overflow content with a clear and readable font size to ensure a clean viewing experience even with larger JSON structures.
 
Hence, the @flownet/form-json-view module is an essential tool to visually display and interact with JSON data, that brings convenience and easy understanding for end-users who need to work with complex JSON structures.