# Undocumented code and its location

**AIPlayer.vb**

    Public Sub New(ByVal game As BattleShipsGame)
        MyBase.New(game)
    End Sub

**AiHardPlayer.vb**

    Private _CurrentState As AIStates = AIStates.Searching
    Private _Targets As New Stack(Of Target)()
    Private _LastHit As New List(Of Target)()
    Private _CurrentTarget As Target

    Public Sub New(ByVal game As BattleShipsGame)
        MyBase.New(game)
    End Sub

**Ship.vb**

    Public ReadOnly Property Column() As Integer
        Get
            Return _col
        End Get
    End Property

    Public ReadOnly Property Direction() As Direction
        Get
            Return _direction
        End Get
    End Property

    Public ReadOnly Property IsDestroyed() As Boolean
        Get
            Return Hits = Size
        End Get
    End Property

**Adapter.vb**

Region "ISeaGrid Members"

End Region

**Player.vb**

    Public Sub New(ByVal controller As BattleShipsGame)
        _game = controller

        'for each ship add the ships name so the seagrid knows about them
        For Each name As ShipName In [Enum].GetValues(GetType(ShipName))
            If name <> ShipName.None Then
                _Ships.Add(name, New Ship(name))
            End If
        Next

        RandomizeDeployment()
    End Sub

**utilityFunction.vb**

''' </summary>

Module UtilityFunctions

    Public Const FIELD_TOP As Integer = 122

    Public Const FIELD_LEFT As Integer = 349

    Public Const FIELD_WIDTH As Integer = 418

    Public Const FIELD_HEIGHT As Integer = 418

    Public Const MESSAGE_TOP As Integer = 548

    Public Const CELL_WIDTH As Integer = 40

    Public Const CELL_HEIGHT As Integer = 40

    Public Const CELL_GAP As Integer = 2

    Public Const SHIP_GAP As Integer = 3

    Private ReadOnly SMALL_SEA As Color = SwinGame.RGBAColor(6, 60, 94, 255)

    Private ReadOnly SMALL_SHIP As Color = Color.Gray

    Private ReadOnly SMALL_MISS As Color = SwinGame.RGBAColor(1, 147, 220, 255)

    Private ReadOnly SMALL_HIT As Color = SwinGame.RGBAColor(169, 24, 37, 255)

    Private ReadOnly LARGE_SEA As Color = SwinGame.RGBAColor(6, 60, 94, 255)

    Private ReadOnly LARGE_SHIP As Color = Color.Gray

    Private ReadOnly LARGE_MISS As Color = SwinGame.RGBAColor(1, 147, 220, 255)

    Private ReadOnly LARGE_HIT As Color = SwinGame.RGBAColor(252, 2, 3, 255)

    Private ReadOnly OUTLINE_COLOR As Color = SwinGame.RGBAColor(5, 55, 88, 255)

    Private ReadOnly SHIP_FILL_COLOR As Color = Color.Gray

    Private ReadOnly SHIP_OUTLINE_COLOR As Color = Color.White

    Private ReadOnly MESSAGE_COLOR As Color = SwinGame.RGBAColor(2, 167, 252, 255)

    Public Const ANIMATION_CELLS As Integer = 7

    Public Const FRAMES_PER_CELL As Integer = 8

**GameResources.vb**

some of it has comments its just very little



