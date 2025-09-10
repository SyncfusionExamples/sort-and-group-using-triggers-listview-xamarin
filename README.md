**[View document in Syncfusion Xamarin Knowledge base](https://www.syncfusion.com/kb/12557/how-to-apply-sorting-and-grouping-using-triggers-in-xamarin-forms-listview-sflistview)**

## Sample

```xaml
 <StackLayout>
    <Button x:Name="sortButton" Text="Change sort direction" HeightRequest="50"/>
    <syncfusion:SfListView x:Name="listView" ItemSpacing="16,0,16,0" 
                            ItemSize="60"
                            ItemsSource="{Binding ContactsInfo}">

        <syncfusion:SfListView.Triggers>
            <DataTrigger TargetType="syncfusion:SfListView" Binding="{Binding SortDirection}" Value="Ascending">
                <Setter Property="DataSource">
                    <Setter.Value>
                        <data:DataSource>
                            <data:DataSource.GroupDescriptors>
                                <data:GroupDescriptor PropertyName="ContactType"/>
                            </data:DataSource.GroupDescriptors>
                            <data:DataSource.SortDescriptors>
                                <data:SortDescriptor PropertyName="ContactName" Direction="Ascending"/>
                            </data:DataSource.SortDescriptors>
                        </data:DataSource>
                    </Setter.Value>
                </Setter>
                <Setter Property="GroupHeaderTemplate">
                    <Setter.Value>
                        <DataTemplate>
                            <Grid BackgroundColor="Green" HeightRequest="50">
                                <Label Text="{Binding Key}" FontAttributes="Bold"/>
                            </Grid>
                        </DataTemplate>
                    </Setter.Value>
                </Setter>
            </DataTrigger>

            <DataTrigger TargetType="syncfusion:SfListView" Binding="{Binding SortDirection}" Value="Descending">
                <Setter Property="DataSource">
                    <Setter.Value>
                        <data:DataSource>
                            <data:DataSource.GroupDescriptors>
                                <data:GroupDescriptor PropertyName="ContactType"/>
                            </data:DataSource.GroupDescriptors>
                            <data:DataSource.SortDescriptors>
                                <data:SortDescriptor PropertyName="ContactName" Direction="Descending"/>
                            </data:DataSource.SortDescriptors>
                        </data:DataSource>
                    </Setter.Value>
                </Setter>
                <Setter Property="GroupHeaderTemplate">
                    <Setter.Value>
                        <DataTemplate>
                            <Grid BackgroundColor="Red" HeightRequest="50">
                                <Label Text="{Binding Key}" FontAttributes="Bold"/>
                            </Grid>
                        </DataTemplate>
                    </Setter.Value>
                </Setter>
            </DataTrigger>
        </syncfusion:SfListView.Triggers>

        <syncfusion:SfListView.ItemTemplate >
            <DataTemplate>
                <code>
                . . .
                . . .
                <code>
            </DataTemplate>
        </syncfusion:SfListView.ItemTemplate>
    </syncfusion:SfListView>
</StackLayout>

C#:

SortButton.Clicked += SortButton_Clicked;

private void SortButton_Clicked(object sender, EventArgs e)
{
    var viewModel = SortButton.BindingContext as ContactsViewModel;

    if (viewModel.SortDirection == ListSortDirection.Ascending)
        viewModel.SortDirection = ListSortDirection.Descending;
    else
        viewModel.SortDirection = ListSortDirection.Ascending;
}
```