Filter Explorer application demonstrates some of the image editing capabilities and performance of the Nokia Imaging SDK by allowing the user to apply a number of filter layers to existing or newly captured photos.

## Getting started

### Compatibility

Filter Explorer is compatible with Windows Phone 8 devices.

### Using the prebuilt installation package

Download the XAP file and install it on your device by using the Application Deployment tool that comes with the Windows Phone 8 SDK.

### Building the application

Download the application solution [#Downloads source code] and open the `ImageProcessingApp.sln` file in the Microsoft Visual Studio Express for Windows Phone 8. Start building and running the application by hitting F5 or selecting ''Start Debugging'' from the ''Debug'' menu.

## Design

Filter Explorer opens up into a mosaic style photo stream of user's Camera Roll photos. Photos in photo stream are filtered, each photo with one random filter, and the photos rotate in a quick pace revealing the same photo rendered with another randomly selected filter again and again.

Selecting a photo directly from the stream or by using the gallery picker or camera capture button takes the user to the main photo editing page. On this page tapping on the plus sign takes the user to a filter selection page. Selecting a filter takes the user back to the main photo editing page with the newly selected filter applied to the photo. Multiple filters can be stacked on top of each other again by tapping on the plus sign, and the "Applied filters" indicator in the top of the screen displays the currently applied filters.

[[Image(/files/screenshots/filterexplorer_stream.png, 200px)]]
[[Image(/files/screenshots/filterexplorer_original.png, 200px)]]
[[Image(/files/screenshots/filterexplorer_filters.png, 200px)]]
[[Image(/files/screenshots/filterexplorer_filtered.png, 200px)]]

Version 1.1. deploys renewed visual appearance (new green theme), but no functional changes compared to version 1.0. 

## Implementation

### Architecture overview

Here's a class diagram showing the overall structure of the application. Notice that only the most relevant attributes, methods and relations are depicted here.

[[Image(/files/documentation/architecture.png)]]

### User interface

User interface (`Pages` namespace):
 * `StreamPage` displays user's Camera Roll photos with random filters applied to them.
 * `PhotoPage` displays the image that is currently being edited (with pinch zooming).
 * `FilterPage` displays thumbnails of filters that can be applied to the image being edited.
 * `AboutPage` contains some information about the application.

Application data model (`Models` namespace):
 * `PhotoModel` is the main model for a image editing session. It holds the image data, an editing session and the filters that have been applied to the image.
 * `FilterModel` represents one filter in Filter Explorer. Notice that one Filter Explorer application filter may consist of many Nokia Imaging SDK `IFilters`.
 * `FiltersModel` represents a collection of Filter Explorer application specific filters (of type `FilterModel`).
 * `StreamItemModel` represents a single photo in the photo stream.

`Controls` namespace contains application specific custom UI controls and their viewmodels. `Converters` and `Helpers` namespaces contain utility classes.

### Initiating editing session

Initiating an editing session happens by instantiating a Nokia Imaging SDK `EditingSession` with an image data buffer.

```c#
using Nokia.Graphics;
using Nokia.Graphics.Imaging;
using Nokia.InteropServices.WindowsRuntime;

...

/// <summary>
/// Photo model is the central piece for keeping the state of the image being edited.
/// It contains the main image editing session and the filters that have been applied
/// to the image.
/// </summary>
public class PhotoModel : IDisposable
{
    private EditingSession _session = null;

    ...

    /// <summary>
    /// Get and set image data buffer.
    /// </summary>
    public IBuffer Buffer
    {
        get
        {
            IBuffer buffer;

            ...

            return buffer;
        }

        set
        {
            if (_session == null)
            {
                _session = new EditingSession(value);

                foreach (FilterModel fm in AppliedFilters)
                {
                    foreach (IFilter f in fm.Components)
                    {
                        _session.AddFilter(f);
                    }
                }

                Width = _session.Dimensions.Width;
                Height = _session.Dimensions.Height;
            }
            else
            {
                ...
            }
        }
    }

    public double Width { get; private set; }
    public double Height { get; private set; }

    ...
}
```

### Applying filters

Filters are applied to the editing session by using the `void EditingSession.AddFilter(IFilter filter)` method.

```c#
...

public class PhotoModel : IDisposable
{
    ...

    public List<FilterModel> AppliedFilters { get; set; }

    ...

    /// <summary>
    /// Check if there are filters applied that can be removed.
    /// </summary>
    public bool CanUndoFilter
    {
        get
        {
            return _session.CanUndo();
        }
    }

    ...

    /// <summary>
    /// Apply filter to image. Notice that FilterModel may consist of many IFilter components.
    /// </summary>
    /// <param name="filter">Filter to apply</param>
    public void ApplyFilter(FilterModel filter)
    {
        AppliedFilters.Add(filter);

        foreach (IFilter f in filter.Components)
        {
            _session.AddFilter(f);
        }

        // crop filters may change dimensions so re-read them
        Width = _session.Dimensions.Width;
        Height = _session.Dimensions.Height;
    }

    /// <summary>
    /// Undo last applied filter (if any).
    /// </summary>
    public void UndoFilter()
    {
        if (CanUndoFilter)
        {
            AppliedFilters.RemoveAt(AppliedFilters.Count - 1);

            _session.Undo();

            // undoing crop filters may change dimensions so re-read them
            Width = _session.Dimensions.Width;
            Height = _session.Dimensions.Height;
        }
    }

    ...
}
```

### Rendering image

An image representing the current editing session with applied filters is rendered with the `IAsyncAction EditingSession.RenderToBitmapAsync(Bitmap bitmap)` method. Similarly, a JPEG buffer can be rendered with
the `IAsyncOperation<IBuffer> EditingSession.RenderToJpegAsync()` method.

```c#
...

public class PhotoModel : IDisposable
{
    ...

    /// <summary>
    /// Renders current image with applied filters to the given bitmap.
    /// </summary>
    /// <param name="bitmap">Bitmap to render to</param>
    public async Task RenderBitmapAsync(WriteableBitmap bitmap)
    {
        await _session.RenderToBitmapAsync(bitmap.AsBitmap());
    }

    /// <summary>
    /// Renders current image with applied filters to a buffer and returns it.
    /// Meant to be used where the filtered image is for example going to be
    /// saved to a file.
    /// </summary>
    /// <returns>Buffer containing the filtered image data</returns>
    public async Task<IBuffer> RenderFullBufferAsync()
    {
        IBuffer buffer;

        try
        {
            buffer = await _session.RenderToJpegAsync();
        }
        catch (Exception ex)
        {
            buffer = null;
        }

        return buffer;
    }

    /// <summary>
    /// Renders a thumbnail of requested size from the center of the current image with
    /// filters applied.
    /// </summary>
    /// <param name="side">Side length of square thumbnail to render</param>
    /// <returns>Rendered thumbnail bitmap</returns>
    public async Task<Bitmap> RenderThumbnailBitmapAsync(int side)
    {
        int minSide = (int)Math.Min(Width, Height);

        Windows.Foundation.Rect rect = new Windows.Foundation.Rect()
        {
            Width = minSide,
            Height = minSide,
            X = (Width - minSide) / 2,
            Y = (Height - minSide) / 2,
        };

        _session.AddFilter(FilterFactory.CreateCropFilter(rect));

        Bitmap bitmap = new Bitmap(new Windows.Foundation.Size(side, side), ColorMode.Ayuv4444);

        try
        {
            await _session.RenderToBitmapAsync(bitmap, OutputOption.Stretch);
        }
        catch (Exception ex)
        {
            bitmap = null;
        }

        _session.Undo();

        return bitmap;
    }

    ...
}
```

### Rendering the photo stream

In Filter Explorer, a specific `StreamRenderingHelper` class was created to render both asynchronously and also fast a 
large number of photos to be displayed on the photo stream page.

```c#
...

/// <summary>
/// View model representing a single photo item in the application's Camera Roll photo stream.
/// </summary>
public class StreamItemViewModel : INotifyPropertyChanged
{
    ...

    /// <summary>
    /// Photo stream mosaic layout has images of three sizes.
    /// </summary>
    public enum Size
    {
        None,
        Small,
        Medium,
        Large
    };

    /// <summary>
    /// Size of the needed bitmap to represent this photo stream item.
    /// </summary>
    public Size RequestedSize { get; private set; }

    ...

    /// <summary>
    /// Method to be called when a bitmap has been rendered for this photo stream item.
    /// 
    /// Starts animated transition to the new image.
    /// </summary>
    /// <param name="bitmap">New image bitmap</param>
    public void TransitionToImage(WriteableBitmap bitmap)
    {
        ...
    }

    ...
}

/// <summary>
/// Helper class for asynchronously rendering many images in a fast pace. Rendering is done
/// by invoking many single quick rendering operations in the calling thread's dispatcher.
/// </summary>
public class StreamRenderingHelper : INotifyPropertyChanged
{
    private List<StreamItemViewModel> _priorityQueue = new List<StreamItemViewModel>();
    private List<StreamItemViewModel> _standardQueue = new List<StreamItemViewModel>();
    private bool _enabled = false;
    private int _processingNow = 0;
    private int _processingMax = 18;

    public bool Busy { get; set; }

    /// <summary>
    /// Enable or disable processing of rendering queue.
    /// </summary>
    public bool Enabled
    {
        get
        {
            return _enabled;
        }

        set
        {
            if (_enabled != value)
            {
                _enables = value;

                ...

                if (_enabled)
                {
                    EnsureProcessing();
                }
            }
        }
    }

    /// <summary>
    /// Total amount of photo stream items currently in the rendering queue.
    /// </summary>
    public int Count
    {
        get
        {
            return _priorityQueue.Count + _standardQueue.Count;
        }
    }

    ...

    /// <summary>
    /// Adds a photo stream item to the rendering queue.
    /// 
    /// Item's void TransitionToImage(WriteableBitmap) will be called when rendering has been completed.
    /// </summary>
    /// <param name="item">Photo stream item to add</param>
    /// <param name="priority">True if rendering this item is high priority, otherwise false</param>
    public void Add(StreamItemViewModel item, bool priority)
    {
        if (priority)
        {
            _priorityQueue.Add(item);
        }
        else
        {
            _standardQueue.Add(item);
        }

        EnsureProcessing();
    }

    ...

    /// <summary>
    /// Ensures that images are being rendered.
    /// </summary>
    private void EnsureProcessing()
    {
        for (int i = 0; _enabled && _processingNow < _processingMax && _processingNow < Count; i++)
        {
            Process();
        }
    }

    /// <summary>
    /// Begins a photo stream item rendering process loop. Loop is executed asynchronously item by item
    /// until there are no more items in the queue.
    /// </summary>
    private async void Process()
    {
        _processingNow++;

        while (_enabled && Count > 0)
        {
            StreamItemViewModel item;

            if (_priorityQueue.Count > 0)
            {
                ...

                item = _priorityQueue[0];
                _priorityQueue.RemoveAt(0);
            }
            else
            {
                item = _standardQueue[0];
                _standardQueue.RemoveAt(0);
            }

            try
            {
                WriteableBitmap bitmap = null;

                using (MemoryStream thumbnailStream = new MemoryStream())
                {
                    if (item.RequestedSize == StreamItemViewModel.Size.Large)
                    {
                        bitmap = new WriteableBitmap(280, 280);
                        item.Model.Picture.GetImage().CopyTo(thumbnailStream);
                    }
                    else if (item.RequestedSize == StreamItemViewModel.Size.Medium)
                    {
                        bitmap = new WriteableBitmap(140, 140);
                        item.Model.Picture.GetThumbnail().CopyTo(thumbnailStream);
                    }
                    else
                    {
                        bitmap = new WriteableBitmap(70, 70);
                        item.Model.Picture.GetThumbnail().CopyTo(thumbnailStream);
                    }

                    using (EditingSession session = new EditingSession(thumbnailStream.GetWindowsRuntimeBuffer()))
                    {
                        Windows.Foundation.Rect rect;

                        if (session.Dimensions.Width > session.Dimensions.Height)
                        {
                            rect = new Windows.Foundation.Rect()
                            {
                                Width = session.Dimensions.Height,
                                Height = session.Dimensions.Height,
                                X = session.Dimensions.Width / 2 - session.Dimensions.Height / 2,
                                Y = 0
                            };
                        }
                        else
                        {
                            rect = new Windows.Foundation.Rect()
                            {
                                Width = session.Dimensions.Width,
                                Height = session.Dimensions.Width,
                                X = 0,
                                Y = session.Dimensions.Height / 2 - session.Dimensions.Width / 2
                            };
                        }

                        session.AddFilter(FilterFactory.CreateCropFilter(rect));

                        if (item.Model.Filter != null)
                        {
                            foreach (IFilter f in item.Model.Filter.Components)
                            {
                                session.AddFilter(f);
                            }
                        }

                        await session.RenderToBitmapAsync(bitmap.AsBitmap());
                    }
                }
                    
                item.TransitionToImage(bitmap);
            }
            catch (Exception ex)
            {
                item.TransitionToImage(null);
            }
        }

        _processingNow--;

        ...
    }
}
```

### Rendering filter selection thumbnails

Entering the filter selection page in the application displays a number of filtered thumbnails of the current image at once, and this needs to happen quickly to have a good user experience. This was achieved by rendering a subset of the thumbnails synchronously and only then releasing the calling thread. Rendering the thumbnails is so fast that it's barely noticeable that the call is blocking while rendering the subset.

```c#
...

public class FilterPage : PhoneApplicationPage
{
    ...

    private bool Busy { get; set; }

    ...

    private async void FilterPage_Loaded(object sender, RoutedEventArgs e)
    {
        await RenderAsync();
    }

    /// <summary>
    /// Asynchronously renders filter image thumbnails.
    /// </summary>
    private async Task RenderAsync()
    {
        if (!Busy)
        {
            Busy = true;

            int side = 136;

            try
            {
                Bitmap bitmap = await App.PhotoModel.RenderThumbnailBitmapAsync(side);

                await RenderThumbnailsAsync(bitmap, side, App.FilterModel.ArtisticFilters, StandardFiltersWrapPanel);
                await RenderThumbnailsAsync(bitmap, side, App.FilterModel.EnhancementFilters, EnhancementFiltersWrapPanel);
            }
            catch (Exception ex)
            {
                NavigationService.GoBack();
            }

            Busy = false;
        }
    }

    /// <summary>
    /// For the given bitmap renders filtered thumbnails for each filter in given list and populates
    /// the given wrap panel with the them.
    ///
    /// For quick rendering, renders 10 thumbnails synchronously and then releases the calling thread.
    /// </summary>
    /// <param name="bitmap">Source bitmap to be filtered</param>
    /// <param name="side">Side length of square thumbnails to be generated</param>
    /// <param name="list">List of filters to be used, one per each thumbnail to be generated</param>
    /// <param name="panel">Wrap panel to be populated with the generated thumbnails</param>
    private async Task RenderThumbnailsAsync(Bitmap bitmap, int side, List<FilterModel> list, WrapPanel panel)
    {
        using (EditingSession session = new EditingSession(bitmap))
        {
            int i = 0;

            foreach (FilterModel filter in list)
            {
                WriteableBitmap writeableBitmap = new WriteableBitmap(side, side);

                foreach (IFilter f in filter.Components)
                {
                    session.AddFilter(f);
                }

                Windows.Foundation.IAsyncAction action = session.RenderToBitmapAsync(writeableBitmap.AsBitmap());

                i++;

                if (i % 10 == 0)
                {
                    // async, give control back to UI before proceeding
                    await action;
                }
                else
                {
                    // synchroneous, we keep the CPU for ourselves
                    Task task = action.AsTask();
                    task.Wait();
                }

                PhotoThumbnail photoThumbnail = new PhotoThumbnail()
                {
                    Bitmap = writeableBitmap,
                    Text = filter.Name,
                    Width = side,
                    Margin = new Thickness(6)
                };

                photoThumbnail.Tap += (object sender, System.Windows.Input.GestureEventArgs e) =>
                {
                    App.PhotoModel.ApplyFilter(filter);
                    App.PhotoModel.Dirty = true;

                    NavigationService.GoBack();
                };

                panel.Children.Add(photoThumbnail);

                session.UndoAll();
            }
        }
    }
}
```