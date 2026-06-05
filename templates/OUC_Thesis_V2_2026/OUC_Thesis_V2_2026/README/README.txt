%================================================
% 中国海洋大学硕博学位论文 LaTeX 模板使用说明
% 作者：王保山
% 时间：2025年3月15日
% QQ号：1968336945 (发现问题请及时联系我)
% 微信公众号：台劳公式（发现问题请私信我）
%================================================
% 注意：
%   此模板向海大所有学生免费，
%   祝毕业顺利！
%                 ------作者
%================================================
0. 字体字号
   各标题、正文均已按海大学位论文要求设置好，可
   直接编辑论文，不必关心字体字号要求。提示，在
   正文可使用 \zhengwenset 命令设置字体字号。
%================================================
1. 关于论文题目、作者等 （以下3个省略\newcommand）
   {\dedicatedto}{谁}         设置“谨以此论文献给”谁 （新版本无此项）
   {\titlename}{中文论文名}   设置学位论文的中文题目
   {\titlenameEN}{英文论文名} 设置学位论文的英文题目
%================================================
2. 关于模板的章节设置
     章 ------>       \section   % 编号从1开始
     节 ------>    \subsection   % 编号从1开始
   小节 ------> \subsubsection   % 编号从1开始
   注意：附录中只提供一级标题添加章节，命令为
           \appendixsection{附录A名称}
           \appendixsection{附录B名称}
   注意：建议在奇数页开始新的一章（习惯上是这样）
         用 \kongbaiye 开始新的一章
%================================================
3. 关于标题设置的命令 （参见各章节tex）
   \titlebox{#1}{#2}     % 添加标题框，参数{#1}为
      % 标题框的宽度比例，0~1
      % {#2}为标题名\titlename或\titlenameEN
   \refname                       参考文献
   \contentsname                  目~~~~~~录
   \listfigurename                 插~~~~~~图
   \listtablename                  表~~~~~~格
   \statementtitle                 独~~~~创~~~~声~~~~明
   \authorizationtitle         学位论文版权使用授权书
   \abstracttitle               摘~~~~~~要
   \abstractENtitle             Abstract
   \acknowledgetitle             致~~~~~~谢
   \vitatitle                         个人简历
   \researchtitle                 在学期间发表的学术论文与研究成果
%================================================
4. 文章结构举例
   扉页                  已设置好，无需修改
   答辩签字页            已设置好，无需修改
   独创声明及授权页      已设置好，无需修改
   摘要                  标题已设置好
   Abstract                             标题已设置好
   目录                  自动生成
   插图目录                             自动生成
   表格目录                             自动生成
   1 前言                ------>             \section{前言}
   2 数学                ------>             \section{数学}
        2.1 数学方法   ------>          \subsection{数学方法}
        2.2 数学应用   ------>          \subsection{数学应用}
            2.2.1 物理 ------>       \subsubsection{物理}
            2.2.2 化学 ------>       \subsubsection{化学}
            2.2.3 生物 ------>       \subsubsection{生物}
   3 我心中的数学        ------>             \section{我心中的数学}
        3.1 有趣的数学 ------>          \subsection{有趣的数学}
        3.2 优美的数学 ------>          \subsection{优美的数学}
   4 总结                        ------>             \section{总结}
   参考文献                    ------>  \begin{thebibliography}{99} ... \end{thebibliography}                            ------>         \begin{appendix}
     附录 A 数学有用与无用的讨论    ------>    \appendixsection{数学有用与无用的讨论}
     附录 B 数学之歌                ------>    \appendixsection{数学之歌}
                                                         \end{appendix}
   攻读博士学位期间取得的研究成果
   致谢
   个人简历
%================================================
5. 参考文献的引用格式
   \cite{}
   参考文献放在上标需要使用命令\upcite{}
   连续的文献引用将变为紧缩形式，如[1,2,3,4] --> [1-4]
   若想使用作者年代引用法的朋友，可以考虑natbib宏包
%================================================
6. 图的添加举例 （新版本请参见各章节tex）
   \begin{figure}[htbp]
          \begin{center}
           \mbox{
             \includegraphics[width=0.7\textwidth]{图片名称}
               }
             \captions[图在图目录中的名称]{图在正文中的名称}
             % 或\captions{图在正文中的名称} 即 图在图目录中的名称 = 图在正文中的名称
             \label{标签名} % 便于引用，图的引用格式已设置为“图 1-2”的形式
                                           % 附录中的图形式为 “图 A-1”
         \end{center}
     \end{figure}
%================================================
7. 表的添加举例 （\captions与图类似，引用格式已设置为“表 1-2”的形式） （新版本请参见各章节tex）
   \begin{table}[htbp]
         \begin{center}
             \captions[几种杂交格式的配置。]{几种杂交格式的配置，其中``$\surd$"表示杂交格式使用了相应的方法。}
             \label{tab:scheme}
             \begin{tabular}{lcccc} \hline
                                    & Hybrid-Fast格式 & Hybrid-RT格式     & Hybrid-RTS格式   & Hybrid-MR格式 \\ \hline
               边缘集               & $ \bfS $      & $ \tilde{\bfS}  $   & $ \tilde{\bfS} $ &         \\ %\hline
               区间调整             & $\surd$       & $\surd$             & $\surd$          &         \\ %\hline
               Levinson-Durbin算法  & $\surd$       & $\surd$             & $\surd$          &         \\ %\hline
               IAMQ-RBF-Fast方法    & $\surd$       &                     &                  &         \\ %\hline
               Tukey's boxplot方法  &               & $\surd$             & $\surd$          &         \\ %\hline
               区域分解             &               &                     & $\surd$          &         \\ %\hline
               MR方法               &               &                     &                  & $\surd$ \\ \hline
          \end{tabular}
      \end{center}
     \end{table}
%================================================
8. 定义、公理等的添加举例 （与公式一样，可加 label 便于引用）
   \begin{definition}
          给定分段光滑函数$f(x)$，若其在$x_i$处的左右极限不相等$ f^{+}\neq f^{-} $，
         则$f(x)$在$x_i$处存在间断(或跳跃)，间断的程度(强弱)由$[f] = \left|f^{+}- f^{-}\right|$
         定义，其中$ f^{+},~f^{-} $分别为
         \begin{equation}
           f^{+} = \lim_{x\rightarrow x_{i}^{+}} f(x),\qquad
           f^{-} = \lim_{x\rightarrow x_{i}^{-}} f(x).
         \end{equation}
   \end{definition}
%================================================
9. 算法的添加举例 （与公式一样，可加 label 便于引用）
   \begin{Algorithm}
         \label{tab:Algorithm_1}
         {\rm IAMQ-RBF方法。}\par
         \begin{algorithm}[H]%[htbp]
             \SetKwData{Index}{Index}
             \LinesNumbered
             \BlankLine
             设置形状参数为正常数，$\eps_i = \eps >0 $\par
             \For{$k = 1,2,\ldots, N$}{
             计算展开系数$\vlmd$和标准化浓度图$\bfC$，并生成边缘集$\bfS$和标识$\Flag$\par
             设置$\eps_i = 0, \forall x_i\in \bfS$\par
             \lIf{$ \big\|\vf^{(k)}-\vf^{(k-1)}\big\|_2 \leq \delta $}{
                 返回边缘集$\bfS$和标识~$\Flag$~并停机
             }
         }
         \end{algorithm}
     \end{Algorithm}
%================================================
10. 程序代码的添加举例
     \begin{shaded}
     \begin{lstlisting}
     function c = FD_coeff( k, x0, x )
     % This code use the symbolic variables to compute the coefficients c of k'th
     % derivative at the center point x0 with the desired stencil points x.
     % The approximation order of the k'th derivative with the coefficients c is
     % length(x) - k.
     %
     % For example,
     %   >> c = FD_coeff( 2, 1/2, -2:3 )  % dx = 1 for the stencil points x
     %   c =
     %   [ -5/48, 13/16, -17/24, -17/24, 13/16, -5/48]

     n = length( x );                    % "The number of the stencil points"

     A = sym(  ones(n,n) );
     b = sym( zeros(n,1) ); b(k+1) = factorial( k );  % "The right hand side"

     h = sym( (x(:)-x0)' );

     for i = 2:n                         % "Creat Vandermonde matrix"
         A(i,:) = sym( (h.^(i-1)) ) ;
     end

     c = (A\b)';                         % "The coefficients"
     \end{lstlisting}
     \end{shaded}
%================================================
11. 其他内容与CTeX一致
    Windows下直接用WinEdt编辑即可，点击PDFTeXify按钮或者PDFLaTeX按钮即可；
    其他系统请按照PDFTeXify按钮的对应操作生成PDF文件。
    注意：PDFTeXify编译文件可以查看pdf文件，但产生的书签有乱码；
          PDFLaTeX 编译文件不能查看pdf文件，查看PDF文件需要手动打开，
                   但连续用PDFLaTeX编译 两次 产生的书签则无乱码。
                                 参见 BUG REPORT 1
%================================================





%================================================
% BUG REPORT
%================================================
1. 2018年10月6日
   PDFTeXify编译文件产生的书签有乱码（但不影响论文打印、查重、提交），
   这是由于书签（*.out文件）的GBK编码没有转化为Unicode编码的缘故，
   解决方案可参考：https://jingyan.baidu.com/article/48206aeadf2b4c216bd6b372.html
   或者使用PDFLaTeX按钮编译文件两次（第一次无书签，第二次产生中文书签且无乱码）
   或者在PDF文件中手动修改书签为中文（一般要放到论文终稿后操作）
%================================================
