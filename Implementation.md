![implementation](https://github.com/pskenny/pargon-podcast/blob/master/Resources/Implementation.png)
# Implementation
***

## Code
***

### XAML Code (Key Snippets)
XAML code for the media player sets its x:name to player so it can access it through C# code we set auto play to false so the episodes don't start playing as soon as they are clicked. In the transport controls we have disabled components we do not need.

``` xaml
<!--Meida player-->
        <Grid x:Name="mediagrid" Grid.Column="3" Grid.ColumnSpan="2" Grid.Row="3"  Background="#FCC3C3C3">
            <MediaPlayerElement 
            x:Name="player"
            AutoPlay="False"
            AreTransportControlsEnabled="True" 
            Background="#FF131313" >
                <MediaPlayerElement.TransportControls>
                    <MediaTransportControls IsCompact = "True" IsFullWindowButtonVisible = "False" IsZoomButtonVisible = "False"/>
                </MediaPlayerElement.TransportControls>
            </MediaPlayerElement>
        </Grid>
```

XAML code for the channel list this uses a list view with an x:name of LVchannelList so it can be accessed through the C# code the list view using data binding is bound to the channel class and takes the title of the channels as its names for each item in the list view there is also a delete button for each item in the list view that when clicked will remove the item from the list.

``` xaml
<!--chanel list pannel-->
        <Grid x:Name="FirstGrid" Grid.Column="1" Grid.Row="1" Grid.RowSpan="1" Background="#FF474747">
            <ListView x:Name="LVchannelList" IsItemClickEnabled="True" ItemClick="LVchannelList_ItemClick" FontFamily="Source Code Pro Black" FontSize="12" FontWeight="Bold" Margin="0,0,5,0">
                <ListView.Background>
                    <LinearGradientBrush EndPoint="0.5,1" StartPoint="0.5,0">
                        <GradientStop Color="#FF5F5F5F" Offset="0.213"/>
                        <GradientStop Color="#FFA2A2A2" Offset="1"/>
                    </LinearGradientBrush>
                </ListView.Background>
                <ListView.ItemContainerStyle>
                    <Style TargetType="ListViewItem">
                        <Setter Property="HorizontalContentAlignment" Value="Stretch" />
                    </Style>
                </ListView.ItemContainerStyle>
                <ListView.ItemTemplate>
                    <DataTemplate>
                        <Grid>
                            <Grid.ColumnDefinitions>
                                <ColumnDefinition Width="Auto"/>
                                <ColumnDefinition Width="*"/>  
                            </Grid.ColumnDefinitions>
                            <TextBlock Text="{Binding Title}" Grid.Column="0"  ></TextBlock>
                            <Button x:Name="deleteButton" Content="Delete" Grid.Column="1" FontSize="8"  Click="deleteButton_Click" Tag="{Binding Title}" />
                        </Grid>
                    </DataTemplate>
                </ListView.ItemTemplate>
            </ListView>
        </Grid>
```

Add new podcast button x:name add podcast so it can be accessed via C# code creates a flyout when clicked this flyout has a text box for the user to enter a podcast URL and a confirm or cancel button.

```xaml
<Button x:Name="addPodcast" Grid.Column="1" Grid.Row="2" Grid.RowSpan="2" Padding="10" MinWidth="200" Content="+" FontSize="40" HorizontalAlignment="Center">
            <Button.Flyout>
                <Flyout x:Name="addFlyout">
                    <Grid x:Name="grdFlyout">
                        <Grid.ColumnDefinitions>
                            <ColumnDefinition/>
                            <ColumnDefinition/>
                            
                        </Grid.ColumnDefinitions>
                        <Grid.RowDefinitions>
                            <RowDefinition/>
                            <RowDefinition/>
                        </Grid.RowDefinitions>

                    <TextBox x:Name="newChannelText" MinWidth="200" Grid.Column="0" Grid.ColumnSpan="2" Grid.Row="0"/>
                    <Button x:Name="Confirm" Content="Confirm" Grid.Row="1" Grid.Column="0" Margin="2" Click="Confirm_Click"/>
                    <Button x:Name="Cancel" Content="Cancel" Grid.Row="1" Grid.Column="1" Margin="2" Click="Cancel_Click"/>
                    </Grid>
                </Flyout>
            </Button.Flyout>
        </Button>
```

### C# Code

Main setup section of C# code creates the ObservableCollection channelList of type Channel this list will store all channel objects for the program. in the MainPage() C# UWP default setup happens in this.initializeComponents() we then set the itemsource of our XAML Channel list to this Channel list observable collection

```c#
ObservableCollection<Channel> channelList = new ObservableCollection<Channel>();
        public MainPage()
        {
            this.InitializeComponent();
            LVchannelList.ItemsSource = channelList;
        }
```

LoadAudio function takes in a string and creates a new URI from this string it then sets the media players source to this path

```c#
private void LoadAudio(string path)
        {
            // Creates new URI from episode path
            Uri pathUri = new Uri(path);
            // Sets players media source to the specified path
            player.Source = MediaSource.CreateFromUri(pathUri);
        }
```

When an items for the XAML channel list is click we change the item source for the episode list to that channels episode list.

```c#
private void LVchannelList_ItemClick(object sender, ItemClickEventArgs e)
        {
            // When channel is clicked from channel list view load the episode list for the channel to the episode list view
            Channel temp = (Channel)e.ClickedItem;
            LVepisodeList.ItemsSource = temp.EpisodeList;

        }
```

When an item from the episode list is clicked the episodes enclosure URL is sent to the load audio function to load the audio into the media player.

```c#
private void LVepisodeList_ItemClick(object sender, ItemClickEventArgs e)
        {
            // When an episode is clicked in the episode list view load the audio from the episodes enclosure Url
            Episode temp = (Episode)e.ClickedItem;
            LoadAudio(temp.EnclosureUrl);
        }
```

C# code the changes the media players playback speed when the XAML playback speed buttons are clicked.

```c#
 // Buttons that change the media player playback speed
        private void PlaybackRate1_Click(object sender, RoutedEventArgs e)
        {
            player.MediaPlayer.PlaybackSession.PlaybackRate = 1;
        }

        private void PlaybackRate15_Click(object sender, RoutedEventArgs e)
        {
            player.MediaPlayer.PlaybackSession.PlaybackRate = 1.5;
        }

        private void PlaybackRate2_Click(object sender, RoutedEventArgs e)
        {
            player.MediaPlayer.PlaybackSession.PlaybackRate = 2;
        }
```

When the user has entered a new channel URL and clicks confirm that URL is stored in a string and sent to the get Channel function in the XmlHandler this returns a channel which is then added to the channel list and the database and when if the cancel button is clicked the flyout is closed.

```c#
private void Confirm_Click(object sender, RoutedEventArgs e)
        {
            string userInput = newChannelText.Text;
            newChannelText.Text = "";
            Channel channel = XmlHandler.GetChannel(userInput);
            // Add channel to list
            channelList.Add(channel);
            // Add channel to DB
            DbAccess.AddChannel(channel);
        }

private void Cancel_Click(object sender, RoutedEventArgs e)
        {
            addFlyout.Hide();
        }
```

This is the C# code that is run when the XAML delete button is clicked we get the sender.tag as a string this is the title of the channel we then return the channel from channel list with this title and remove it from the channel list and the database.

```c#
private void deleteButton_Click(object sender, RoutedEventArgs e)
        {
                string channelToRemove = (sender as Button).Tag as String;
                Channel toRemove = channelList.FirstOrDefault(a => a.Title.Equals(channelToRemove));
                if (toRemove != null)
                {
                    channelList.Remove(toRemove);
                }

                DbAccess.DeleteChannel(toRemove.Id);

            }
            
        }
```

## Database

Upon app initialisation the DbAccess class checks if database tables are created and if not creates them ([see DbAccess init method](https://github.com/pskenny/paragon-podcast/blob/master/AccessLibrary/DbAccess.cs#L51) and [App class](https://github.com/pskenny/paragon-podcast/blob/master/Paragon%20Podcast/App.xaml.cs#L36)).

On the initialisation of the MainPage tries to load channels from the database and set them as the source for the channel list with the [GetChannels method](https://github.com/pskenny/paragon-podcast/blob/c42eb8a0e75eb145da9b6f653176b0808e720193/AccessLibrary/DbAccess.cs#L138).

The XAML code invokes a Channel object pass to DbAccess method [AddChannel](https://github.com/pskenny/paragon-podcast/blob/c42eb8a0e75eb145da9b6f653176b0808e720193/AccessLibrary/DbAccess.cs#L68) to add the object data to the database, taking out parameters and adding them to the parameters of the SQLite statement. After adding the channel, it goes through the same steps [iterating](https://github.com/pskenny/paragon-podcast/blob/c42eb8a0e75eb145da9b6f653176b0808e720193/AccessLibrary/DbAccess.cs#L89) over the episodes in the channel and using the [AddEpisode](https://github.com/pskenny/paragon-podcast/blob/c42eb8a0e75eb145da9b6f653176b0808e720193/AccessLibrary/DbAccess.cs#L98) method to add the episode to the database.

XAML code also invokes the removal of a channel, passing a Channel object ID using the [DeleteChannel](https://github.com/pskenny/paragon-podcast/blob/c42eb8a0e75eb145da9b6f653176b0808e720193/AccessLibrary/DbAccess.cs#L118) method. It executes a SQLite statement to remove all entries of channels and episodes with the ID given.

## XML Parsing

When a link is submitted to the [MainPage XAML](https://github.com/pskenny/paragon-podcast/blob/c42eb8a0e75eb145da9b6f653176b0808e720193/Paragon%20Podcast/MainPage.xaml.cs#L123) it's immediately passed through the XML parser and a Channel object is retrieved if possible. This object is then passed to the DbAccess class to add it to the database.

XML parsing is done using the standard library. XML attributes are [selected](https://github.com/pskenny/paragon-podcast/blob/c42eb8a0e75eb145da9b6f653176b0808e720193/Paragon%20Podcast/XmlHandler.cs#L33), if available, and added to the object being created. If they're not available a black string is passed. This is repeated for all RSS attributes and finally the Channel object is returned.

## Installation & Configuration Guide

***

### Installation

1. Clone the Repository to a local directory
2. Download Visual Studio 2017
3. Open Visual Studio solution from repository (.sln file)
4. Build solution 
5. Solution is now ready to be run.

## Configuration

1. You can run the solution in debug mode witch will display test podcast channels.
2. You can run the solution in release mode witch will be a clean slate.

You will find these controls on the main toolbar in Visual Studio

## User Guide

***

When The Program is opened you will have Empty Channel and Episode lists to add a new podcast to the program. Click on the large + button this will prompt you with a text box to enter your podcasts URL. Click confirm and the podcast will be added to your channels list. Click on this channel it will load all of the episodes for this channel to the episode list. Click on which episode you wish to listen to. Click Witch episode you wish to listen to the episodes audio file will be loaded into the media player you can then click play. Above the media play are 3 play back speed controls 1x being the default speed and also having options for 1.5x and 2x speed. If you wish to delete a podcast from your channel list you will find a delete button on the right hand side of the podcast. 



