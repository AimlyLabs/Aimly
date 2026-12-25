using System;using System.Collections.Generic;using System.Drawing;using System.Drawing.Drawing2D;using System.IO;using System.IO.Compression;using System.Linq;using System.Runtime.InteropServices;using System.Windows.Forms;

class Cross{ public string Name="Neu"; public int Key=0; public int[] Px=new int[Z.N*Z.N];
 public int Out=0,GlowC=unchecked((int)0xFF00FF8C),GlowS=0,GlowW=2;
 public int L,T=2,G,D,S=1;
 public string Par(){return L+","+T+","+G+","+D+","+S;}
 public void SetPar(string p){var a=p.Split(new[]{','});L=int.Parse(a[0]);T=int.Parse(a[1]);G=int.Parse(a[2]);D=int.Parse(a[3]);S=int.Parse(a[4]);}
 // Werte aus den Pixeln ablesen, falls keine gespeichert sind
 public void Guess(){int m=Z.N/2,x=m,first=0,start=0,len=0,segs=0;while(x<Z.N){if(Px[m*Z.N+x]==0){x++;continue;}int a=x;while(x<Z.N&&Px[m*Z.N+x]!=0)x++;if(segs++==0&&a==m)first=x-a;start=a;len=x-a;}
  L=0;G=0;D=0;if(segs==0)return;if(segs>1||first==0){L=Math.Min(20,len);G=Math.Max(0,Math.Min(15,start-m-1));int n=0;for(int y=0;y<Z.N;y++)if(Px[y*Z.N+start+len-1]!=0)n++;T=Math.Max(1,Math.Min(9,n));}
  if(first>0)D=Math.Min(9,first*2-T%2);}
 public string Code(){var m=new MemoryStream();using(var d=new DeflateStream(m,CompressionMode.Compress)){var w=new BinaryWriter(d);foreach(var p in Px)w.Write(p);w.Write(Out);w.Write(GlowC);w.Write(GlowS);w.Write(GlowW);}return "ZK2-"+Convert.ToBase64String(m.ToArray());}
 public void Read(string c){bool alt=c.StartsWith("ZK1-");using(var d=new DeflateStream(new MemoryStream(Convert.FromBase64String(c.Substring(4))),CompressionMode.Decompress)){var r=new BinaryReader(d);for(int i=0;i<Px.Length;i++)Px[i]=r.ReadInt32();
   if(!alt){Out=r.ReadInt32();GlowC=r.ReadInt32();GlowS=Math.Max(0,Math.Min(100,r.ReadInt32()));GlowW=Math.Max(1,Math.Min(4,r.ReadInt32()));}
   else for(int i=0;i<Px.Length;i++)if(Px[i]==unchecked((int)0xFF000000)){Px[i]=0;Out=unchecked((int)0xFF000000);}}}
 public void Set(int x,int y,int c){if(x>=0&&y>=0&&x<Z.N&&y<Z.N)Px[y*Z.N+x]=c;}
 // t=Dicke l=Laenge g=Abstand d=Punktgroesse
 public void Make(int c,int l,int t,int g,int d,bool o){Array.Clear(Px,0,Px.Length);int m=Z.N/2,h=t/2,e=1-t%2;if(d>0&&d%2!=t%2)d++;
  for(int i=0;i<l;i++)for(int j=0;j<t;j++){int a=g+1+i,b=j-h;Set(m+a,m+b,c);Set(m-e-a,m+b,c);Set(m+b,m+a,c);Set(m+b,m-e-a,c);}
  for(int x=0;x<d;x++)for(int y=0;y<d;y++)Set(m-d/2+x,m-d/2+y,c);
  Out=o?(Out!=0?Out:unchecked((int)0xFF000000)):0;}
 public void Four(int x,int y,int c){int m=Z.N/2;Set(m+x,m+y,c);Set(m-1-x,m+y,c);Set(m+x,m-1-y,c);Set(m-1-x,m-1-y,c);}
 public int[] Render(){int n=Z.N;var r=(int[])Px.Clone();
  if(Out!=0)for(int i=0;i<r.Length;i++)if(Px[i]==0&&Near(Px,i%n,i/n,1))r[i]=Out;
  if(GlowS>0){var s=(int[])r.Clone();for(int i=0;i<r.Length;i++)if(s[i]==0)for(int d=1;d<=GlowW;d++)if(Near(s,i%n,i/n,d)){r[i]=((GlowS*140/100/d)<<24)|(GlowC&0xFFFFFF);break;}}
  return r;}
 static bool Near(int[] a,int x,int y,int d){for(int v=-d;v<=d;v++)for(int u=-d;u<=d;u++){int p=x+u,q=y+v;if(p>=0&&q>=0&&p<Z.N&&q<Z.N&&a[q*Z.N+p]!=0)return true;}return false;}
 public void Draw(Graphics g,int ox,int oy,int s){var r=Render();for(int i=0;i<r.Length;i++)if(r[i]!=0)using(var b=new SolidBrush(Color.FromArgb(r[i])))g.FillRectangle(b,ox+i%Z.N*s,oy+i/Z.N*s,s,s);}
}

class Overlay:Form{ public Cross C;public int S=1,Dx,Dy,Err;
 [StructLayout(LayoutKind.Sequential)]struct PT{public int X,Y;}
 [StructLayout(LayoutKind.Sequential,Pack=1)]struct BF{public byte Op,Flags,Alpha,Format;}
 [DllImport("user32.dll",SetLastError=true)]static extern bool UpdateLayeredWindow(IntPtr h,IntPtr dst,ref PT pos,ref PT size,IntPtr src,ref PT srcPos,int key,ref BF blend,int flags);
 [DllImport("user32.dll")]static extern bool SetWindowPos(IntPtr h,IntPtr after,int x,int y,int w,int ht,int flags);
 [DllImport("gdi32.dll")]static extern IntPtr CreateCompatibleDC(IntPtr dc);
 [DllImport("gdi32.dll")]static extern IntPtr SelectObject(IntPtr dc,IntPtr o);
 [DllImport("gdi32.dll")]static extern bool DeleteObject(IntPtr o);
 [DllImport("gdi32.dll")]static extern bool DeleteDC(IntPtr dc);
 public Overlay(){FormBorderStyle=FormBorderStyle.None;ShowInTaskbar=false;StartPosition=FormStartPosition.Manual;}
 protected override CreateParams CreateParams{get{var p=base.CreateParams;p.ExStyle|=0x80000|0x20|0x80|0x8|0x8000000;return p;}}
 protected override bool ShowWithoutActivation{get{return true;}}
 public void Place(){if(C==null)return;var r=Screen.PrimaryScreen.Bounds;int w=Z.N*S;
  using(var bmp=new Bitmap(w,w,System.Drawing.Imaging.PixelFormat.Format32bppArgb)){using(var g=Graphics.FromImage(bmp))C.Draw(g,0,0,S);
   IntPtr dc=CreateCompatibleDC(IntPtr.Zero),h=bmp.GetHbitmap(Color.FromArgb(0)),old=SelectObject(dc,h);
   var pos=new PT{X=r.X+r.Width/2-w/2+Dx,Y=r.Y+r.Height/2-w/2+Dy};var size=new PT{X=w,Y=w};var zero=new PT();var bf=new BF{Alpha=255,Format=1};
   Err=UpdateLayeredWindow(Handle,IntPtr.Zero,ref pos,ref size,dc,ref zero,0,ref bf,2)?0:Marshal.GetLastWin32Error();
   SelectObject(dc,old);DeleteObject(h);DeleteDC(dc);}
  Top1();}
 public void Top1(){SetWindowPos(Handle,new IntPtr(-1),0,0,0,0,0x13);}
}

class Editor:Control{ public Z App;const int Cell=9;
 public Editor(){DoubleBuffered=true;Size=new Size(Z.N*Cell+1,Z.N*Cell+1);}
 protected override void OnPaint(PaintEventArgs e){var g=e.Graphics;g.Clear(Z.Panel1);
  using(var p=new Pen(Z.Line)){for(int i=0;i<=Z.N;i++){g.DrawLine(p,i*Cell,0,i*Cell,Height);g.DrawLine(p,0,i*Cell,Width,i*Cell);}}
  App.Cur.Draw(g,0,0,Cell);using(var p=new Pen(Z.Accent,2))g.DrawRectangle(p,(Z.N/2-App.Even)*Cell,(Z.N/2-App.Even)*Cell,(1+App.Even)*Cell,(1+App.Even)*Cell);}
 void Paint1(MouseEventArgs e){if(e.Button!=MouseButtons.Left&&e.Button!=MouseButtons.Right)return;int x=e.X/Cell,y=e.Y/Cell,c=e.Button==MouseButtons.Left?App.Color1.ToArgb():0;
  App.Cur.Set(x,y,c);if(App.Mirror.Checked){int q=Z.N-1-App.Even;App.Cur.Set(q-x,y,c);App.Cur.Set(x,q-y,c);App.Cur.Set(q-x,q-y,c);}App.Changed();}
 protected override void OnMouseDown(MouseEventArgs e){Paint1(e);} protected override void OnMouseMove(MouseEventArgs e){Paint1(e);}
}

class Z:Form{
 public const int N=51;
 public static Color Bg=Color.FromArgb(11,9,16),Panel1=Color.FromArgb(24,20,35),Line=Color.FromArgb(51,42,74),Accent=Color.FromArgb(139,32,240),Ink=Color.FromArgb(242,242,246);
 [DllImport("user32.dll")]static extern short GetAsyncKeyState(int k);
 [DllImport("user32.dll")]static extern bool SetProcessDPIAware();
 List<Cross> list=new List<Cross>();int cur;public Cross Cur{get{return list[cur];}}
 public Color Color1=Color.FromArgb(0,255,140);public CheckBox Mirror,Outline,On,Ads;
 public int Even{get{int a=N,b=-1;for(int i=0;i<N*N;i++)if(Cur.Px[i]!=0){a=Math.Min(a,i%N);b=Math.Max(b,i%N);}return b<0?1-(int)th.Value%2:(a+b)%2;}}
 Overlay ov=new Overlay();Editor ed;ListBox lb=new ListBox();TextBox name=new TextBox();Button bind;NumericUpDown len,th,gap,dot,sc,dx,dy;
 bool waiting,loading;int ticks;Rectangle screen;bool[] was=new bool[256];Timer timer=new Timer{Interval=15};NotifyIcon tray;
 string profil="Standard";ComboBox profiles;int hover=-1;Button colBtn;
 static string Dir{get{return Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),"Aimly");}}
 string File1{get{return Path.Combine(Dir,"profile",profil+".txt");}}
 static void Fit(NumericUpDown n,int v){n.Value=Math.Max(n.Minimum,Math.Min(n.Maximum,v));}
 void FillProfiles(){loading=true;profiles.Items.Clear();foreach(var f in Directory.GetFiles(Path.Combine(Dir,"profile"),"*.txt"))profiles.Items.Add(Path.GetFileNameWithoutExtension(f));
  if(!profiles.Items.Contains(profil))profiles.Items.Add(profil);profiles.SelectedItem=profil;loading=false;}
 void Open(string n){profil=n;list.Clear();undo=null;waiting=false;bind.Text="Taste belegen";Load1();FillProfiles();Refill(0);Save1();}
 void NewProfile(){using(var f=new Form{Text="Aimly: Neues Profil",ClientSize=new Size(320,100),FormBorderStyle=FormBorderStyle.FixedDialog,StartPosition=FormStartPosition.CenterParent,MinimizeBox=false,MaximizeBox=false,Icon=Icon}){
   var t=new TextBox{Left=16,Top=16,Width=288};var ok=new Button{Text="Speichern",Left=204,Top=56,Width=100,DialogResult=DialogResult.OK};f.Controls.Add(t);f.Controls.Add(ok);f.AcceptButton=ok;
   if(f.ShowDialog(this)!=DialogResult.OK)return;var n=string.Join("",t.Text.Split(Path.GetInvalidFileNameChars())).Trim();if(n=="")return;
   if(File.Exists(Path.Combine(Dir,"profile",n+".txt"))){MessageBox.Show("Ein Profil mit diesem Namen gibt es schon.");return;}
   Save1();profil=n;Save1();FillProfiles();}}
 void DeleteProfile(){if(profiles.Items.Count<2){MessageBox.Show("Das letzte Profil kann nicht gelöscht werden.");return;}
  if(MessageBox.Show("Profil „"+profil+"“ löschen?","Aimly",MessageBoxButtons.YesNo)!=DialogResult.Yes)return;
  try{File.Delete(File1);}catch{}profiles.Items.Remove(profil);Open(profiles.Items[0].ToString());}

 Button B(string t,int x,int y,int w,Action a){var b=new Button{Text=t,Left=x,Top=y,Width=w,Height=32,FlatStyle=FlatStyle.Flat,BackColor=Panel1,ForeColor=Ink};b.FlatAppearance.BorderColor=Line;b.FlatAppearance.MouseOverBackColor=Line;b.FlatAppearance.MouseDownBackColor=Accent;b.Cursor=Cursors.Hand;b.MouseEnter+=(s,e)=>b.FlatAppearance.BorderColor=Accent;b.MouseLeave+=(s,e)=>b.FlatAppearance.BorderColor=Line;b.Click+=(s,e)=>a();Controls.Add(b);return b;}
 void L(string t,int x,int y){Controls.Add(new Label{Text=t,Left=x,Top=y+3,AutoSize=true});}
 NumericUpDown Num(string t,int y,int min,int max,int v){L(t,710,y);var n=new NumericUpDown{Left=850,Top=y,Width=80,Minimum=min,Maximum=max,Value=v,BackColor=Panel1,ForeColor=Ink};Controls.Add(n);return n;}
 CheckBox Chk(string t,int y,bool v){var c=new CheckBox{Text=t,Left=710,Top=y,Width=230,Checked=v};Controls.Add(c);return c;}

 Z(){Text="Aimly";ClientSize=new Size(1190,730);BackColor=Bg;ForeColor=Ink;Font=new Font("Segoe UI",13f,GraphicsUnit.Pixel);FormBorderStyle=FormBorderStyle.FixedSingle;MaximizeBox=false;StartPosition=FormStartPosition.CenterScreen;
  L("Deine Crosshairs",16,12);lb.SetBounds(16,40,190,340);lb.BackColor=Panel1;lb.ForeColor=Ink;lb.BorderStyle=BorderStyle.None;lb.ItemHeight=42;lb.IntegralHeight=false;lb.DrawMode=DrawMode.OwnerDrawFixed;
  lb.DrawItem+=(s,e)=>{if(e.Index<0||e.Index>=list.Count)return;bool sel=(e.State&DrawItemState.Selected)!=0;using(var b=new SolidBrush(sel?Accent:e.Index==hover?Line:Panel1))e.Graphics.FillRectangle(b,e.Bounds);var c=list[e.Index];var box=new Rectangle(e.Bounds.X+4,e.Bounds.Y+4,34,34);using(var b=new SolidBrush(Bg))e.Graphics.FillRectangle(b,box);e.Graphics.SetClip(box);c.Draw(e.Graphics,box.X+17-N/2,box.Y+17-N/2,1);e.Graphics.ResetClip();TextRenderer.DrawText(e.Graphics,c.Name+(c.Key==0?"":"  ["+KeyName(c.Key)+"]"),Font,new Rectangle(e.Bounds.X+44,e.Bounds.Y,e.Bounds.Width-44,e.Bounds.Height),sel?Color.White:Ink,TextFormatFlags.VerticalCenter|TextFormatFlags.EndEllipsis);};
  lb.SelectedIndexChanged+=(s,e)=>{if(!loading&&lb.SelectedIndex>=0)Select1(lb.SelectedIndex);};lb.Cursor=Cursors.Hand;lb.MouseMove+=(s,e)=>{int h=lb.IndexFromPoint(e.Location);if(h!=hover){hover=h;lb.Invalidate();}};lb.MouseLeave+=(s,e)=>{hover=-1;lb.Invalidate();};Controls.Add(lb);
  name.SetBounds(16,390,190,26);name.BackColor=Panel1;name.ForeColor=Ink;name.TextChanged+=(s,e)=>{if(!loading){Cur.Name=name.Text.Replace("|","");lb.Invalidate();}};Controls.Add(name);
  bind=B("Taste belegen",16,426,190,()=>{waiting=true;bind.Text="Taste drücken (Esc = keine)";});
  B("Neu",16,466,92,()=>Add(new Cross()));B("Kopieren",114,466,92,()=>{var c=new Cross{Name=Cur.Name+" 2"};c.Read(Cur.Code());c.SetPar(Cur.Par());Add(c);});
  B("Löschen",16,504,190,()=>{if(list.Count>1){list.RemoveAt(cur);Refill(Math.Max(0,cur-1));}});
  ed=new Editor{App=this,Left=228,Top=16};Controls.Add(ed);
  L("Links malen, rechts löschen",228,482);Mirror=new CheckBox{Text="Spiegeln (4-fach)",Left=550,Top=482,Width=145,Checked=false};Controls.Add(Mirror);
  Button col=null;col=colBtn=B("Farbe wählen",228,520,130,()=>{using(var d=new ColorDialog{Color=Color1,FullOpen=true})if(d.ShowDialog()==DialogResult.OK){Color1=d.Color;col.ForeColor=d.Color;}});col.ForeColor=Color1;
  B("Code kopieren",364,520,110,()=>{Clipboard.SetText(Cur.Code());});B("Code einfügen",480,520,110,Import);B("Bild laden",596,520,92,LoadPng);
  L("Baukasten",710,16);len=Num("Länge",46,0,20,6);th=Num("Dicke",78,1,9,2);th.ValueChanged+=(s,e)=>{if(ed!=null)ed.Invalidate();};gap=Num("Abstand",110,0,15,3);dot=Num("Punkt",142,0,9,1);
  Outline=Chk("Rand",176,true);B("Baukasten anwenden",710,206,220,()=>{Keep();Cur.L=(int)len.Value;Cur.T=(int)th.Value;Cur.G=(int)gap.Value;Cur.D=(int)dot.Value;Cur.Make(Color1.ToArgb(),(int)len.Value,(int)th.Value,(int)gap.Value,(int)dot.Value,Outline.Checked);Changed();});
  L("Overlay",710,260);sc=Num("Größe (Faktor)",290,1,6,1);dx=Num("Versatz X",322,-200,200,0);dy=Num("Versatz Y",354,-200,200,0);
  On=Chk("Crosshair anzeigen (F8)",390,true);Ads=Chk("Beim Zielen (rechte Maus) aus",418,false);
  L("F7  nächstes Crosshair\nF8  an / aus\nF9  Fenster öffnen / minimieren",710,462);
  sc.ValueChanged+=(s,e)=>{if(!loading){Cur.S=(int)sc.Value;Changed();}};foreach(var n in new[]{dx,dy})n.ValueChanged+=(s,e)=>Changed();
  L("Rand und Glow",960,16);
  outBtn=B("Randfarbe",960,46,214,()=>Pick(ref Cur.Out));glowBtn=B("Glow-Farbe",960,86,214,()=>Pick(ref Cur.GlowC));
  L("Glow Stärke (0 = aus)",960,132);glow=new TrackBar{Left=952,Top=156,Width=230,Maximum=100,TickFrequency=10};Controls.Add(glow);
  L("Glow Breite",960,212);gw=new NumericUpDown{Left=1094,Top=212,Width=80,Minimum=1,Maximum=4,Value=2,BackColor=Panel1,ForeColor=Ink};Controls.Add(gw);
  glow.ValueChanged+=(s,e)=>{if(!loading){Cur.GlowS=glow.Value;Changed();}};gw.ValueChanged+=(s,e)=>{if(!loading){Cur.GlowW=(int)gw.Value;Changed();}};
  Outline.CheckedChanged+=(s,e)=>{if(!loading){Cur.Out=Outline.Checked?unchecked((int)0xFF000000):0;Changed();}};
  L("Klick ersetzt das Crosshair",16,586);B("Rückgängig",740,580,190,Undo);
  var cat=Combo(230,580,230,"Profis (nachgebaut)","Klassiker","Kreuze","Punkte","Kreise","T-Form","X-Form");
  var farbe=Combo(474,580,140,"Grün","Cyan","Weiß","Gelb","Pink","Rot","Orange","Blau");
  var gal=new FlowLayoutPanel{Left=12,Top=618,Width=1170,Height=108,AutoScroll=true};Controls.Add(gal);var tip=new ToolTip();
  Action fill=()=>{var old=gal.Controls.Cast<Control>().ToArray();gal.Controls.Clear();tip.RemoveAll();foreach(var o in old)o.Dispose();bool pro=cat.SelectedIndex==0;farbe.Enabled=cat.SelectedIndex>1;
   foreach(var row in Library(cat.SelectedIndex,Colors[farbe.SelectedIndex])){var p=row.Split(new[]{','});var c=new Cross{Name=p[0]};Build(c,p);
    var tile=new Panel{Width=pro?78:52,Height=pro?66:48,Margin=new Padding(3),BackColor=Panel1,Cursor=Cursors.Hand};
    tile.Paint+=(s,e)=>{c.Draw(e.Graphics,tile.Width/2-N/2,24-N/2,1);if(pro)TextRenderer.DrawText(e.Graphics,c.Name,Font,new Rectangle(0,46,tile.Width,18),Ink,TextFormatFlags.HorizontalCenter);};
    tile.MouseEnter+=(s,e)=>{tile.BackColor=Line;using(var g=tile.CreateGraphics())using(var q=new Pen(Accent,2))g.DrawRectangle(q,1,1,tile.Width-2,tile.Height-2);};tile.MouseLeave+=(s,e)=>{tile.BackColor=Panel1;tile.Invalidate();};tile.Click+=(s,e)=>{Keep();Array.Copy(c.Px,Cur.Px,c.Px.Length);Cur.Out=c.Out;Cur.L=int.Parse(p[3]);Cur.T=int.Parse(p[4]);Cur.G=int.Parse(p[5]);Cur.D=int.Parse(p[6]);Select1(cur);};tip.SetToolTip(tile,c.Name);gal.Controls.Add(tile);}};
  cat.SelectedIndexChanged+=(s,e)=>fill();farbe.SelectedIndexChanged+=(s,e)=>fill();fill();
  foreach(Control c in Controls)c.Top+=72;
  var logo=new Bitmap(System.Reflection.Assembly.GetExecutingAssembly().GetManifestResourceStream("logo"));
  Controls.Add(new PictureBox{Image=logo,SizeMode=PictureBoxSizeMode.Zoom,Left=12,Top=6,Width=64,Height=64,BackColor=Color.Black});
  Controls.Add(new Label{Text="Aimly",Left=84,Top=16,AutoSize=true,Font=new Font("Segoe UI",32f,FontStyle.Bold,GraphicsUnit.Pixel)});
  Controls.Add(new Panel{Left=0,Top=74,Width=1190,Height=2,BackColor=Accent});
  Directory.CreateDirectory(Path.Combine(Dir,"profile"));
  var alt=Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),"Zielkreuz","profile.txt");
  try{if(Directory.GetFiles(Path.Combine(Dir,"profile"),"*.txt").Length==0&&File.Exists(alt))File.Copy(alt,Path.Combine(Dir,"profile","Standard.txt"));
   if(File.Exists(Path.Combine(Dir,"aktiv.txt")))profil=File.ReadAllText(Path.Combine(Dir,"aktiv.txt")).Trim();}catch{}
  L("Profil",700,24);profiles=Combo(750,24,200);
  B("Neues Profil",960,20,110,NewProfile);B("Löschen",1078,20,96,DeleteProfile);
  Load1();FillProfiles();Refill(0);
  profiles.SelectedIndexChanged+=(s,e)=>{if(!loading&&profiles.Text!=profil){Save1();Open(profiles.Text);}};
  MaximizeBox=false;AutoScroll=true;ClientSize=new Size(1190,Math.Min(802,Screen.PrimaryScreen.WorkingArea.Height-40));
  Icon=Icon.ExtractAssociatedIcon(Application.ExecutablePath);
  tray=new NotifyIcon{Icon=Icon,Visible=true,Text="Aimly (F9)"};tray.DoubleClick+=(s,e)=>Toggle();
  Shown+=(s,e)=>{ov.Show();Changed();for(int k=1;k<256;k++)was[k]=GetAsyncKeyState(k)<0;timer.Start();};
  timer.Tick+=(s,e)=>Poll();FormClosing+=(s,e)=>{Save1();tray.Dispose();};
 }
 [DllImport("dwmapi.dll")]static extern int DwmSetWindowAttribute(IntPtr h,int a,ref int v,int size);
 protected override void OnHandleCreated(EventArgs e){base.OnHandleCreated(e);int on=1;try{DwmSetWindowAttribute(Handle,20,ref on,4);}catch{}}
 static string KeyName(int k){if(k>=48&&k<=57)return ((char)k).ToString();if(k==4)return "Maus Mitte";if(k==5)return "Maus 4";if(k==6)return "Maus 5";return ((Keys)k).ToString();}
 static readonly string[] Colors={"00FF8C","00FFFF","FFFFFF","FFFF00","FF40FF","FF3030","FFB547","3C8CFF"};
 // Form und Farbe laut crosshaircode.com, Masse geschätzt
 static readonly string[] Pros={"Peterbot,+,00FFFF,5,2,3,2,1","Bugha,+,00FF00,6,2,3,0,1","Clix,+,FFFFFF,0,2,0,2,1","Mongraal,+,FFFF00,6,2,3,0,1",
  "MrSavage,+,FF40FF,5,2,4,2,1","Veno,+,FF3030,3,2,2,0,1","Acorn,+,00FFFF,6,2,3,0,1","Mero,+,00FF00,0,2,0,4,1","Queasy,+,FFFFFF,6,2,3,0,1",
  "Setty,+,FFFF00,5,2,3,2,1","Kami,+,FF00FF,3,2,2,0,1","EpikWhale,+,00FF00,6,2,3,0,1","Tfue,+,FFFFFF,8,2,4,0,1"};
 static IEnumerable<string> Library(int k,string f){if(k==0)return Pros;if(k==1)return Presets;var r=new List<string>();Action<string,string,int,int,int,int> a=(n,form,l,t,g,d)=>r.Add(n+" "+l+"/"+t+"/"+g+"/"+d+","+form+","+f+","+l+","+t+","+g+","+d+",1");
  if(k==2)foreach(int t in new[]{2,4})foreach(int l in new[]{3,4,5,6,8,10})foreach(int g in new[]{1,3,5})foreach(int d in new[]{0,2})a("Kreuz","+",l,t,g,d);
  if(k==3)for(int d=2;d<=12;d+=2)a("Punkt","+",0,2,0,d);
  if(k==4)foreach(int g in new[]{4,7,10,14,18,22})foreach(int d in new[]{0,2,4})a("Kreis","o",0,2,g,d);
  if(k==5)foreach(int l in new[]{4,6,8})foreach(int t in new[]{2,4})foreach(int g in new[]{1,3,5})a("T","T",l,t,g,2);
  if(k==6)foreach(int l in new[]{3,5,7,9})foreach(int g in new[]{2,4,6})a("X","x",l,2,g,0);
  return r;}
 ComboBox Combo(int x,int y,int w,params string[] items){var c=new ComboBox{Left=x,Top=y,Width=w,DropDownStyle=ComboBoxStyle.DropDownList,FlatStyle=FlatStyle.Flat,BackColor=Panel1,ForeColor=Ink};c.Items.AddRange(items);if(items.Length>0)c.SelectedIndex=0;Controls.Add(c);return c;}
 void Pick(ref int target){using(var d=new ColorDialog{FullOpen=true,Color=target==0?Color.Black:Color.FromArgb(target)})if(d.ShowDialog()==DialogResult.OK){target=d.Color.ToArgb();Select1(cur);}}
 Button outBtn,glowBtn;TrackBar glow;NumericUpDown gw;
 // Name,Form,Farbe,Laenge,Dicke,Abstand,Punkt,Rand
 static readonly string[] Presets={
  "Klassisch,+,00FF8C,6,2,3,0,1","Klassisch mit Punkt,+,00FF8C,5,2,3,1,1","Kompakt,+,00FFFF,3,2,2,0,1","Winzig,+,FFFFFF,2,2,1,0,1",
  "Dick,+,00FF00,5,4,3,0,1","Weit offen,+,FFFF00,5,2,8,1,1","Geschlossen,+,FF4060,6,2,0,0,1","Lang,+,FFFFFF,12,2,4,0,0",
  "Punkt klein,+,00FF8C,0,2,0,1,1","Punkt mittel,+,FF3030,0,2,0,3,1","Punkt groß,+,00FFFF,0,2,0,5,1","T-Form,T,00FF8C,6,2,3,1,1",
  "T dick,T,FFFF00,5,4,3,0,1","X-Form,x,FF40FF,6,2,3,0,1","X mit Punkt,x,FFFFFF,4,2,3,3,1","Kreis klein,o,00FF8C,0,2,5,1,1",
  "Kreis Schrotflinte,o,FFB547,0,2,14,3,1","Kreis groß,o,00FFFF,0,2,20,1,1","Kreis mit Kreuz,o,FFFFFF,5,2,9,1,1","Winkel,v,00FF00,7,2,0,0,1",
  "Winkel mit Punkt,v,FF3030,6,2,3,3,1","Quadrat,q,FFFF00,0,2,6,1,1","Sniper,+,FF3030,20,2,3,1,0","MP,+,FF40FF,4,4,5,1,1"};
 public static bool Check(){bool all=true;foreach(var row in Presets){var c=new Cross();Build(c,row.Split(new[]{','}));int n=0;bool ok=true;for(int y=0;y<N;y++)for(int x=0;x<N;x++){int v=c.Px[y*N+x];if(v!=0)n++;int q=49-x;if(v!=(q<0?0:c.Px[y*N+q]))ok=false;}if(!ok||n==0){Console.WriteLine("Fehler: "+row);all=false;}}Console.WriteLine(Presets.Length+" Vorlagen symmetrisch: "+all);return all;}
 static void Build(Cross c,string[] p){int col=unchecked((int)0xFF000000)|Convert.ToInt32(p[2],16),l=int.Parse(p[3]),t=int.Parse(p[4]),g=int.Parse(p[5]),d=int.Parse(p[6]),m=N/2;string f=p[1];
  bool plus=f=="+"||f=="T"||f=="o";c.Make(col,plus?l:0,t,f=="o"?(l>0?2:0):g,d,false);
  if(f=="T")for(int y=0;y<m-d/2-1;y++)for(int x=m-t/2;x<m-t/2+t;x++)c.Set(x,y,0);
  if(f=="x")for(int i=g;i<g+l;i++)c.Four(i,i,col);
  if(f=="v")for(int i=0;i<l;i++){c.Set(m-1-i,m+g+i,col);c.Set(m+i,m+g+i,col);}
  if(f=="q")for(int i=0;i<=g;i++){c.Four(i,g,col);c.Four(g,i,col);}
  if(f=="o")for(int i=0;i<=90;i++){double w=i*Math.PI/180;c.Four((int)Math.Round(g*Math.Cos(w)),(int)Math.Round(g*Math.Sin(w)),col);}
  c.Out=p[7]=="1"?unchecked((int)0xFF000000):0;}
 int[] undo;int undoOut;Cross undoOf;
 void Keep(){undoOf=Cur;undo=(int[])Cur.Px.Clone();undoOut=Cur.Out;}
 void Undo(){if(undo==null||!list.Contains(undoOf))return;Array.Copy(undo,undoOf.Px,undo.Length);undoOf.Out=undoOut;undo=null;Select1(cur);}
 void Toggle(){if(WindowState!=FormWindowState.Minimized){Save1();WindowState=FormWindowState.Minimized;}else{WindowState=FormWindowState.Normal;Activate();}}
 void Poll(){for(int k=1;k<256;k++){bool d=GetAsyncKeyState(k)<0,hit=d&&!was[k];was[k]=d;if(!hit)continue;
   if(waiting){if(k<3||k==16||k==17||k==18||(k>=118&&k<=120))continue;Cur.Key=k==27?0:k;if(k!=27)foreach(var c in list)if(c!=Cur&&c.Key==k)c.Key=0;waiting=false;bind.Text="Taste belegen";lb.Invalidate();continue;}
   if(k==120)Toggle();else if(k==119)On.Checked=!On.Checked;else if(k==118)Select1((cur+1)%list.Count);
   else if(ActiveForm!=this||!(name.Focused||ActiveControl is NumericUpDown)){int i=list.FindIndex(c=>c.Key==k);if(i>=0)Select1(i);}}
  bool show=On.Checked&&!(Ads.Checked&&was[2]);if(ov.Visible!=show)ov.Visible=show;
  if(show&&++ticks>=60){ticks=0;if(Screen.PrimaryScreen.Bounds!=screen){screen=Screen.PrimaryScreen.Bounds;ov.Place();}ov.Top1();Text=ov.Err==0?"Aimly":"Aimly: Overlay-Fehler "+ov.Err;}}
 public void Changed(){if(list.Count==0)return;ov.C=Cur;ov.S=Cur.S;ov.Dx=(int)dx.Value;ov.Dy=(int)dy.Value;ov.Place();ed.Invalidate();lb.Invalidate();}
 void Select1(int i){cur=i;loading=true;lb.SelectedIndex=i;name.Text=Cur.Name;Fit(len,Cur.L);Fit(th,Cur.T);Fit(gap,Cur.G);Fit(dot,Cur.D);Fit(sc,Cur.S);foreach(var v in Cur.Px)if(v!=0&&v!=unchecked((int)0xFF000000)){Color1=Color.FromArgb(v);colBtn.ForeColor=Color1;break;}Outline.Checked=Cur.Out!=0;glow.Value=Cur.GlowS;gw.Value=Cur.GlowW;loading=false;Changed();}
 void Refill(int i){loading=true;lb.Items.Clear();foreach(var c in list)lb.Items.Add(c);loading=false;Select1(i);}
 void Add(Cross c){list.Add(c);Refill(list.Count-1);}

 void Import(){try{var t=Clipboard.GetText().Trim();var c=new Cross{Name="Import"};
   if(t.StartsWith("ZK1-")||t.StartsWith("ZK2-"))c.Read(t);else if(t.StartsWith("0;"))Valorant(c,t);else throw new Exception();c.Guess();Add(c);}
  catch{MessageBox.Show("Kopiere zuerst einen Aimly-Code (ZK1-…) oder Valorant-Code (0;…).\nCrosshair-X-Codes werden nicht unterstützt.");}}
 // nur innere Linien und Mittelpunkt
 static void Valorant(Cross c,string t){var a=t.Split(new[]{';'});var v=new Dictionary<string,string>();string sec="";
  for(int i=1;i<a.Length;i++){if(a[i]=="P"||a[i]=="A"||a[i]=="S"){sec=a[i];continue;}if(i+1<a.Length){if(sec=="P")v[a[i]]=a[i+1];i++;}}
  Func<string,int,int> g=(k,def)=>v.ContainsKey(k)?int.Parse(v[k]):def;
  string[] pal={"FFFFFF","00FF00","7FFF00","DFFF00","FFFF00","00FFFF","FF00FF","FF0000"};
  int n=g("c",0);string hex=n<8?pal[n]:v["u"].Substring(0,6);
  c.Make(unchecked((int)0xFF000000)|Convert.ToInt32(hex,16),g("0b",1)==1?g("0l",6):0,Math.Max(1,g("0t",2)),g("0o",3),g("d",0)==1?g("z",2):0,g("h",1)==1);}
 void LoadPng(){using(var d=new OpenFileDialog{Filter="Bilder|*.png;*.bmp"})if(d.ShowDialog()==DialogResult.OK)try{using(var b=new Bitmap(d.FileName)){
    if(b.Width>N||b.Height>N){MessageBox.Show("Das Bild darf höchstens "+N+"×"+N+" Pixel groß sein.");return;}
    var c=new Cross{Name=Path.GetFileNameWithoutExtension(d.FileName)};for(int y=0;y<b.Height;y++)for(int x=0;x<b.Width;x++){var p=b.GetPixel(x,y);if(p.A>127)c.Set((N-b.Width)/2+x,(N-b.Height)/2+y,Color.FromArgb(255,p).ToArgb());}c.Guess();Add(c);}}
   catch{MessageBox.Show("Das Bild konnte nicht gelesen werden.");}}

 void Save1(){try{Directory.CreateDirectory(Path.GetDirectoryName(File1));File.WriteAllText(Path.Combine(Dir,"aktiv.txt"),profil);var l=new List<string>{string.Join("|",new[]{sc.Value,dx.Value,dy.Value,Ads.Checked?1:0}.Select(x=>x.ToString()).ToArray())};
   l.AddRange(list.Select(c=>c.Name.Replace("|","")+"|"+c.Key+"|"+c.Code()+"|"+c.Par()));File.WriteAllLines(File1,l.ToArray());}catch(Exception e){MessageBox.Show("Speichern fehlgeschlagen: "+e.Message);}}
 void Load1(){try{if(File.Exists(File1)){var l=File.ReadAllLines(File1);var o=l[0].Split(new[]{'|'});sc.Value=int.Parse(o[0]);dx.Value=int.Parse(o[1]);dy.Value=int.Parse(o[2]);Ads.Checked=o[3]=="1";
     foreach(var s in l.Skip(1)){var p=s.Split(new[]{'|'});list.Add(new Cross{Name=p[0],Key=int.Parse(p[1])});var n1=list[list.Count-1];n1.Read(p[2]);if(p.Length>3)n1.SetPar(p[3]);else{n1.Guess();n1.S=int.Parse(o[0]);}}}}
   catch{try{File.Copy(File1,File1+".defekt",true);}catch{}}
  if(list.Count==0){string[] n={"Sturmgewehr","Schrotflinte","MP","Sniper","Pistole"};int[,] p={{5,2,3,2},{6,4,7,0},{4,2,2,0},{0,2,0,4},{3,2,2,2}};
   for(int i=0;i<5;i++){var c=new Cross{Name=n[i],Key=49+i};c.Make(Color1.ToArgb(),p[i,0],p[i,1],p[i,2],p[i,3],true);c.Guess();list.Add(c);}}}

 [STAThread]static void Main(){try{bool first;using(var m=new System.Threading.Mutex(true,"AimlyApp2",out first)){
   if(!first){MessageBox.Show("Aimly läuft schon. Drücke F9 oder beende es im Task-Manager.");return;}
   SetProcessDPIAware();Application.EnableVisualStyles();
   Application.ThreadException+=(s,e)=>MessageBox.Show(e.Exception.ToString(),"Aimly Fehler");
   Application.Run(new Z());}}
  catch(Exception e){MessageBox.Show(e.ToString(),"Aimly Startfehler");}}
}
